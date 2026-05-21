# Rapport

## What This Is

Rapport is a conversation-memory layer for the Meta Ray-Ban Display smart glasses. When
you are about to meet someone — or are mid-conversation — the glasses show a glanceable
3-line card: their name, one open loop (a promise you made), and one fresh human detail.
Memory builds automatically from conversations you already have. It is a CRM that
surfaces itself at the moment of contact, not in a tab nobody opens.

**Beachhead users:** Founders, VCs, and BD/sales professionals — high meeting volume,
where forgetting context costs money or trust, and who will already buy $800 glasses.

## Core Value

The glance card appears at the right moment with the right context — automatically —
so you never blank on who someone is or what you owe them.

## Requirements

### Validated

(None yet — ship to validate)

### Active

- [ ] iOS app connects to Google Calendar and detects upcoming meetings + attendees
- [ ] Calendar-triggered glance card renders on the Display before a meeting (3 lines, auto-fade)
- [ ] Audio captured from the glasses streams to backend via WebSocket
- [ ] Backend transcribes audio with speaker labels (Deepgram)
- [ ] Post-meeting: Claude produces a memory record (summary, open loops, 1–2 human facts)
- [ ] Memory record is stored per-person in Supabase
- [ ] Glance card content is served from the person's memory record
- [ ] Neural Band pinch starts/tags a conversation session
- [ ] Operator mode: human pilot operator can compose and push a card to a tester's glasses
- [ ] Per-person and global data wipe
- [ ] Raw audio is discarded after transcription (not persisted unless user opts in)
- [ ] All Meta Toolkit calls are isolated behind the GlassesService protocol interface

### Out of Scope

- Android app — iOS-first for beachhead users
- Microsoft/Outlook calendar — Google Calendar sufficient for v0.1
- Live mid-conversation transcript analysis — post-meeting only for v0.1; add live later
- Public App Store submission — developer preview allows ~100 testers; v0.1 is a pilot
- Facial recognition or biometric identity — **out forever** per Privacy Charter
- Any identity signal other than calendar, spoken name, or manual pinch-tag

## Context

- **Platform:** Meta Ray-Ban Display (2026, developer preview). Monocular glanceable
  display — ~1-second surface, 3 lines then fade. Never port phone UI to it.
- **Developer path:** Native (Meta Wearables Device Access Toolkit, Swift/Kotlin) —
  the only path with microphone access. Web Apps path excluded.
- **Input:** Meta Neural Band (EMG wristband), pinch = "tag this conversation."
- **Hardware availability:** Supply-constrained, US-only. Develop against the Mock
  Device Kit. Toolkit API names are preview (opened May 2026) — confirm against
  `developer.meta.com/wearables`. All Toolkit calls behind `GlassesService` protocol.
- **Pilot target:** 5–10 testers who can connect calendar + glasses, get a
  calendar-triggered card, and produce a memory record after a meeting.
- **GTM:** 100-person pilot (not a store launch). Success signal: testers glance at
  the card and say it helped.

## Constraints

- **Privacy Charter (non-negotiable):** No facial recognition, ever. Consent-first. Data
  minimization — raw audio transient, derived text only. Retention default 12 months.
  On-device first. Users can wipe any person or full store at any time.
- **Tech Stack (fixed):** Swift 6/SwiftUI (iOS 17+), Python 3.12/FastAPI, Supabase,
  Deepgram (streaming + diarization), Claude API (Sonnet 4.6 for cards, Haiku 4.5 for
  classify), `uv` for Python packages, Fly.io/Render for backend.
- **External SDKs behind interfaces:** Meta Toolkit types stay in `GlassesService.swift`.
  Deepgram types stay in `transcription.py`. The rest of the code touches our own types.
- **Logging/PII:** Never log transcript text, audio, names, or card contents — IDs and
  event types only.
- **Secrets:** All config via env vars; never committed. See `infra/.env.example`.

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Native Meta Toolkit path (not Web Apps) | Only native path has microphone access | — Pending |
| Operator mode (Wizard-of-Oz) for v0.1 | Validate card value before automated pipeline is trusted | — Pending |
| Post-meeting analysis only (not live) for v0.1 | Reduces scope and latency complexity; live is an upgrade | — Pending |
| Monorepo (`ios/` + `backend/` + `infra/`) | Small team; shared tooling and single source of truth | — Pending |
| Deepgram for transcription/diarization | Real-time streaming + speaker labels out of the box | — Pending |
| Supabase for DB/Auth/Storage | Managed; no DB ops overhead for a tiny team | — Pending |
| On-device first principle | Privacy positioning + offline resilience | — Pending |

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-05-21 after initialization*
