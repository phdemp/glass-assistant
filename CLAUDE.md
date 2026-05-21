# CLAUDE.md — Rapport

> Working codename: **Rapport**. A conversation-memory layer for Meta Ray-Ban Display
> smart glasses. This file is the source of truth for anyone (human or AI) working in
> this repo. Read it fully before writing code.

---

## 1. What we are building

Rapport helps you remember the **people you already know**. When you are about to meet
someone — or are mid-conversation with them — the glasses show a small, glanceable card:
their name, one open loop (a promise you made), and one fresh human detail. Over time,
the conversations you have *build* that memory automatically.

It is, in effect, a CRM that surfaces itself at the moment of contact instead of living
in a tab nobody opens.

**Beachhead user:** founders, VCs, and BD/sales people — high meeting volume, where
forgetting context costs money or trust, and who will already buy $800 glasses.

---

## 2. THE PRIVACY CHARTER — non-negotiable, read first

These rules override every other consideration in this repo, including velocity and
feature requests. If a task conflicts with them, stop and flag it.

- **NO facial recognition. Ever.** We never identify a person from camera imagery. Not
  for strangers, not for known contacts, not "just to match faces the user already
  added." There is no code path that does face matching. If a feature seems to need it,
  it is the wrong feature.
- **Identity comes from the user's own data**, never from biometrics. Allowed identity
  signals: (a) calendar — who the meeting is with; (b) voice — a name spoken aloud;
  (c) manual — the user tags a session. Nothing else.
- **Consent is the product.** We only ever store memory about people the user has
  deliberately chosen to track. Default is off.
- **Data minimization.** Raw audio is transient — transcribe, extract, then discard the
  audio. We persist derived text (summaries, open loops, facts), not recordings, unless
  the user explicitly opts in to keep a recording.
- **Retention limits.** Conversation memory has a default expiry (configurable, starts
  at 12 months). Users can wipe any person or the whole store at any time.
- **On-device first.** Anything that can run on the phone instead of our backend, does.
- **We are the anti-creepy product.** This charter is also our positioning. Do not
  silently weaken it for a demo.

See `docs/privacy.md` for the full version and the rationale.

---

## 3. Platform reality (Meta Ray-Ban Display, 2026)

Things that constrain the architecture — do not design around wishful versions of these:

- The Display has a **monocular, glanceable** in-lens display. It is a ~1-second
  surface, not a small phone screen. UI = 3 lines, then fade. Never port phone UI.
- Two developer build paths exist. **We use the native path** (Meta Wearables Device
  Access Toolkit, Swift/Kotlin) because it is the only one with **microphone access**.
  The Web Apps path (HTML/CSS/JS) only exposes motion, GPS, gestures, and local
  storage — no mic — so it cannot build our product.
- The Toolkit *extends an existing mobile app* onto the glasses. Hence the iOS app.
- Input on the glasses side is the **Meta Neural Band** (EMG wristband) — pinch/scroll
  gestures. We use a pinch as the "tag this conversation" trigger.
- We are in **developer preview**: builds can be shared with up to ~100 testers, and
  public publishing is limited to select partners. v0.1 is therefore a **pilot**, not a
  store launch. Plan the GTM around a 100-person pilot.
- Hardware is supply-constrained and US-only. **Develop against the Mock Device Kit.**
- Exact Toolkit API names are new (preview opened May 2026) and not pinned in this
  file. Confirm against `developer.meta.com/wearables` docs. All glasses calls MUST sit
  behind our own interface (see §6) so the rest of the code never touches Meta SDK
  types directly.

---

## 4. Architecture

Three layers. Audio flows up, a card flows down.

```
[ Ray-Ban Display ]                  Meta Wearables Device Access Toolkit
  - mic capture            ─────►    (native, Swift)
  - glance card render     ◄─────
  - Neural Band pinch      ─────►
        │
        ▼
[ iOS app — "the client" ]           Swift 6 / SwiftUI
  - hosts the Toolkit integration
  - streams audio chunks to backend over WebSocket
  - holds Google Calendar OAuth, watches for upcoming meetings
  - receives card payloads, forwards them to the glasses
  - local encrypted cache (offline + on-device-first)
        │
        ▼
[ Backend — "the brain" ]            Python 3.12 / FastAPI
  - /ws/audio   : receive audio stream → relay to Deepgram
  - transcription + diarization (Deepgram)
  - intelligence (Claude): summary, open-loop extraction, card generation
  - person/meeting/memory store (Supabase Postgres)
  - operator mode endpoints (Wizard-of-Oz pilot)
        │
        ▼
[ Supabase ]  Postgres + Auth + encrypted Storage
```

**Identity resolution flow (no face recognition):**
calendar event → candidate person → confirmed/refined by spoken name or manual pinch-tag.

---

## 5. Tech stack

| Layer            | Choice                                  | Why |
|------------------|-----------------------------------------|-----|
| Glasses          | Meta Wearables Device Access Toolkit    | Only native path with mic access |
| Mobile client    | Swift 6 + SwiftUI (iOS 17+)             | Toolkit extends a mobile app; beachhead is iPhone |
| Backend          | Python 3.12 + FastAPI (async, WebSocket)| Cleanest glue for audio + AI; first-class async |
| Package mgmt (py)| `uv`                                    | Fast, reproducible |
| Transcription    | Deepgram (streaming + diarization)      | Real-time, gives "who said what" |
| Intelligence     | Claude API                              | Summarization + open-loop extraction + card text |
| — card model     | `claude-sonnet-4-6`                     | Quality-sensitive, modest volume |
| — classify model | `claude-haiku-4-5-20251001`             | Cheap, fast, high-volume triage |
| DB / Auth / Files| Supabase (Postgres, Auth, Storage)      | Managed; no DB ops for a tiny team |
| Calendar         | Google Calendar API (OAuth2)            | Identity trigger; Microsoft Graph later |
| Dev without HW   | Meta Mock Device Kit                    | Real glasses are supply-constrained, US-only |
| Backend hosting  | Fly.io (or Render)                      | Lightweight, fast deploys, WS support |

Pin model IDs via env vars, never hard-code. Current Claude lineup: Opus 4.7 (most
capable), Sonnet 4.6 (balanced — our default), Haiku 4.5 (fast/cheap).

---

## 6. Repo structure

Monorepo.

```
rapport/
├── CLAUDE.md                  # this file
├── README.md
├── ios/                       # Swift companion app
│   ├── Rapport/               # SwiftUI app: auth, calendar, settings
│   ├── RapportGlasses/        # Meta Toolkit integration — ISOLATED here
│   │   └── GlassesService.swift   # protocol; Meta SDK types never leak past this
│   └── Rapport.xcodeproj
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app + WebSocket routes
│   │   ├── routers/           # http + ws endpoints
│   │   ├── services/
│   │   │   ├── transcription.py   # Deepgram client
│   │   │   ├── intelligence.py    # Claude calls (summary, loops, card)
│   │   │   ├── calendar.py        # Google Calendar
│   │   │   └── operator.py        # Wizard-of-Oz pilot mode
│   │   ├── models/            # Pydantic + DB models
│   │   └── core/              # config, security, logging
│   ├── tests/
│   └── pyproject.toml
├── infra/
│   ├── migrations/            # Supabase SQL migrations
│   └── .env.example
└── docs/
    ├── architecture.md
    ├── privacy.md             # the full Privacy Charter
    └── glance-ui.md           # the 3-line card spec
```

**Hard rule:** Meta Toolkit and Deepgram SDK types live only inside their respective
service/module behind an interface (`GlassesService` protocol on iOS, `transcription.py`
on the backend). The rest of the codebase depends on our own types. This keeps us
testable against mocks and survivable if a preview API changes.

---

## 7. MVP scope — v0.1 ("the pilot")

**In:**
- iOS app only.
- Google Calendar connected; app detects upcoming meetings and their attendee.
- **Operator mode** — a human pilot operator can compose and push a card to a tester's
  glasses. This runs our Wizard-of-Oz validation while the real pipeline is built.
- Audio capture from the glasses → backend → Deepgram transcript with speaker labels.
- **Post-meeting** summary: Claude turns the transcript into a memory record (summary,
  open loops, 1–2 human facts) attached to the person.
- The glance card: rendered to the Display, calendar-triggered, 3 lines, auto-fade.
- Manual Neural Band pinch to start/tag a conversation session.
- Per-person and global "wipe my data."

**Explicitly OUT of v0.1 (do not build yet):**
- Android app.
- Microsoft/Outlook calendar.
- Live, mid-conversation transcript analysis (start with post-meeting; add live later).
- Any public store submission (preview only allows ~100 testers).
- Any facial recognition or biometric identity — **out forever**, see §2.

**v0.1 done when:** 5–10 pilot testers can connect calendar + glasses, get a calendar-
triggered card before a meeting, and have a usable memory record after it — and the
operator can also send a manual card. The success signal is behavioral: testers glance
at the card and say it helped.

---

## 8. Build & run

**Backend**
```bash
cd backend
uv sync                                  # install deps
cp ../infra/.env.example .env             # then fill in secrets
uv run uvicorn app.main:app --reload      # dev server on :8000
uv run pytest                             # tests
uv run ruff check . && uv run ruff format .
```

**Supabase (local)**
```bash
supabase start                            # local stack
supabase db push                          # apply infra/migrations
```

**iOS**
```bash
open ios/Rapport.xcodeproj                # build/run in Xcode (iOS 17+ sim)
# Glasses: run against the Meta Mock Device Kit until hardware is on hand.
```

---

## 9. Coding conventions

- **Python:** 3.12, full type hints, `ruff` for lint+format, Pydantic v2 for all
  models, `async`/`await` throughout, `pytest`. No bare `except`. Structured logging.
- **Swift:** Swift 6, SwiftUI, async/await + `Observable`. No force-unwraps in non-test
  code. `swift-format`.
- **Secrets:** never commit. All config via env vars loaded in `core/config.py` /
  iOS build settings. `.env.example` lists every required key with a dummy value.
- **External SDKs behind interfaces** — see §6 hard rule.
- **Logging & PII:** never log transcript text, audio, names, or card contents. Log
  IDs and event types only. A leaked log must never reveal what a user said.
- **Tests:** every backend service has unit tests against mocked external calls. The
  glasses and transcription layers ship with fakes so the app runs with zero hardware
  and zero paid API calls.
- **Commits:** small, conventional-commits style (`feat:`, `fix:`, `chore:`).

---

## 10. Domain glossary

- **Person** — someone the user has chosen to track. Created from a calendar attendee
  or manually. Never auto-created from audio or imagery.
- **Meeting** — a calendar event (or a manually started session) linking the user to
  one or more Persons, with a time window.
- **Session** — a single captured conversation. Belongs to a Meeting. Produces a
  transcript that is processed then discarded.
- **Memory record** — the durable output: summary + open loops + human facts, attached
  to a Person.
- **Open loop** — an unresolved commitment ("you owe her the Q3 deck"). The
  trust-building core of the card; surfaced first.
- **Glance card** — the 3-line payload rendered on the Display. Spec in
  `docs/glance-ui.md`.
- **Operator mode** — the Wizard-of-Oz path: a human composes and sends cards for the
  pilot before the automated pipeline is trusted.

---

## 11. Environment variables

See `infra/.env.example`. Required keys:

```
ANTHROPIC_API_KEY=
CLAUDE_MODEL_CARD=claude-sonnet-4-6
CLAUDE_MODEL_CLASSIFY=claude-haiku-4-5-20251001
DEEPGRAM_API_KEY=
SUPABASE_URL=
SUPABASE_SERVICE_KEY=
GOOGLE_OAUTH_CLIENT_ID=
GOOGLE_OAUTH_CLIENT_SECRET=
META_WEARABLES_APP_ID=
DATA_RETENTION_MONTHS=12
```

---

## 12. When in doubt

1. Does it touch faces or biometrics? → Stop. See §2.
2. Does it port phone UI to the glasses? → Stop. The Display is a 3-line glance.
3. Does it leak transcript/PII into logs? → Stop. See §9.
4. Is the exact Meta API uncertain? → Build behind the interface, mock it, confirm
   against the official preview docs later.
5. Is it outside §7 v0.1 scope? → Note it, park it, do not build it yet.

---

## 13. GSD Workflow

This project uses [Get Shit Done (GSD)](https://github.com/phdempsey/get-shit-done-cc) for planning and execution.

**Planning artifacts:** `.planning/` — PROJECT.md, REQUIREMENTS.md, ROADMAP.md, research/, and per-phase PLAN.md files.

**Workflow commands:**
- `/gsd-discuss-phase N` — gather context and clarify approach before planning
- `/gsd-plan-phase N` — create a detailed PLAN.md for a phase
- `/gsd-execute-phase N` — execute all plans in a phase
- `/gsd-progress` — check current state and advance workflow
- `/gsd-verify-work` — validate that a phase delivered what it promised

**Current state:** Project initialized. 7 phases defined for v0.1 pilot. Start with `/clear` then `/gsd-discuss-phase 1`.

**Phase overview:**
1. Foundation — DB schema, GlassesService boundary, SanitisedLogger, Supavisor
2. Auth & Person Management — sign up, Google Calendar OAuth, person records
3. Audio Pipeline — session capture, Deepgram streaming, transcript storage
4. Memory & Card Generation — Claude extraction, pre-meeting card path
5. Glasses Display — card on real Ray-Ban hardware, Neural Band pinch
6. Operator Mode — Wizard-of-Oz card push for pilot validation
7. Privacy & Pilot Prep — wipe flows, consent onboarding, legal review
