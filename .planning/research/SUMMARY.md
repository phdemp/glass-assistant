# Research Summary — Rapport

**Synthesized from:** STACK.md, FEATURES.md, ARCHITECTURE.md, PITFALLS.md
**Date:** 2026-05-21

---

## Recommended Stack

| Layer | Technology | Version | Key Rationale |
|-------|------------|---------|---------------|
| iOS app | Swift 6 / SwiftUI | iOS 17+ | `@Observable` macro; strict concurrency; no UIKit |
| iOS state | `@Observable` macro only | — | Do NOT mix with `ObservableObject`/`@Published` — double-render bugs |
| iOS WebSocket | `URLSessionWebSocketTask` | Foundation (built-in) | No Starscream; pre-iOS 15 bugs fixed; zero dependency weight |
| iOS auth | supabase-swift | 2.46.0 | SPM; handles JWT refresh natively |
| Google auth | GoogleSignIn-iOS | 9.1.0 | SPM; `serverAuthCode` → Supabase session exchange |
| iOS local cache | SwiftData | iOS 17+ | Simpler than Core Data; native Swift concurrency |
| Backend | Python 3.12 / FastAPI | 0.136.1 | ASGI-native WebSocket; Pydantic v2 built-in |
| Backend server | Uvicorn | 0.42.0 | HTTP + HTTP/2 + WebSocket in one process |
| Package manager | `uv` | latest | 10–100x faster than pip; lockfile; FastAPI-recommended |
| Transcription | Deepgram SDK | **7.2.0** | Nova-3; v7.2.0 critical (fixes `diarize=true` boolean bug) |
| AI / cards | Anthropic SDK | 0.102.0 | Sonnet 4.6 (extraction) + Haiku 4.5 (card compress / classify) |
| Database | Supabase (cloud) | — | Managed Postgres + Auth + RLS; no DB ops |
| Hosting | Fly.io | — | Edge WebSocket; ~$10.70/mo; 35+ regions |
| Glasses SDK | Meta Wearables DAT | v0.7 (preview) | ONLY path with mic access; all type names provisional |
| Linting (Python) | ruff | 0.15.x | Replaces flake8 + black + isort |
| Linting (Swift) | swift-format + SwiftLint | Xcode 16 bundled | swift-format for style; SwiftLint for logic-level catches |

**Critical version constraints:**
- Deepgram 7.2.0 specifically (not v6.x) — fixes `diarize=True` boolean query parameter bug
- `diarize_model=` is NOT accepted on streaming — returns HTTP 400. Use `diarize=True` only
- Never use serverless platforms (Vercel, Lambda, Cloud Run) — cannot hold long-lived WebSockets
- Always connect to Supabase via Supavisor pooler (port 6543), never direct (port 5432)
- Prompt caching for Sonnet 4.6 requires ≥ 1,024 token system prompt

---

## Table Stakes Features (v0.1 — Users Leave Without These)

| Feature | Why Non-Negotiable |
|---------|-------------------|
| Google Calendar connect + attendee parsing | The trigger mechanism; nothing works without it |
| Pre-meeting glance card on Display (3 lines, auto-fade ~1 second) | The core product moment |
| Neural Band pinch → session start/stop | Only supported input; covers non-calendar encounters |
| Audio capture → Deepgram transcription with speaker labels | Memory only builds if audio is captured and attributed |
| Post-meeting Claude extraction: summary + open loops + human facts | The intelligence that makes cards meaningful over time |
| Person + MemoryRecord storage in Supabase with RLS | Without persistence, it's a demo not a product |
| Operator card composition + push (Wizard-of-Oz) | v0.1 trust validation before automated pipeline |
| Per-person and global data wipe | Privacy Charter non-negotiable; primary trust signal |
| Consent-first onboarding (3 screens max) | Legal and ethical floor; founders/VCs are trust-sensitive |
| Graceful "no data" state (first meeting = name only) | Empty placeholder cards destroy trust before it forms |
| Audio discarded after transcription | Privacy Charter; raw audio is transport, not product |

---

## Differentiators

| Differentiator | Why It Matters | Timeline |
|----------------|---------------|----------|
| Glance card at moment of contact (not post-meeting) | Every competitor surfaces context in a tab nobody opens during the meeting | v0.1 |
| "One human fact" field | No CRM does this; they all do deal stage | v0.1 |
| Open loop / promise tracking | Most expensive thing to forget in VC/BD | v0.1 |
| Session-scoped recording (not always-on) | Legal safety + social trust | v0.1 |

**Permanent anti-features (never build):** Facial recognition, voice-print identity, always-on ambient capture, sharing memory records with other users, sentiment/relationship health scoring.

---

## Architecture Decisions

**Protocol boundaries on every external SDK:**

| Boundary | File / Class | Why |
|----------|-------------|-----|
| Meta Toolkit | `GlassesService.swift` | v0.7 preview — API names will change |
| Deepgram | `transcription.py` | Enables mock testing; isolates version migrations |
| iOS → Supabase | Never directly | iOS talks to FastAPI only; backend enforces all auth |

**Card generation latency split (design before writing any extraction code):**

| Path | Trigger | Model | Latency Target |
|------|---------|-------|----------------|
| Pre-meeting glance card | CalendarService T-5 min | Haiku 4.5 + stored records | < 3s; 2-second hard timeout |
| Post-meeting memory extraction | Session close | Sonnet 4.6 async BackgroundTask | < 5 minutes acceptable |

**Identity resolution cascade (no biometrics):**
1. Calendar email match (HIGH confidence)
2. Spoken name scan via Haiku 4.5 + Levenshtein fuzzy match (MEDIUM confidence)
3. Manual pinch-tag + disambiguation UI (HIGHEST confidence)

**Data model core:**
`persons` → `memory_records` → `open_loops` + `human_facts`
`meetings` → `meeting_participants` → persons (with `speaker_label`)
`sessions` → `meetings` (nullable)
`glance_cards` (`source: automated | operator`, `delivered_at`, `expires_at`)

RLS on every table: `user_id = auth.uid()`. Service role key for backend only.

---

## Top Pitfalls to Avoid (Prioritized)

### CRITICAL — Project-ending if ignored

| ID | Pitfall | Prevention | Phase |
|----|---------|------------|-------|
| C6 | Meta Toolkit API instability | `GlassesService.swift` isolation + CI lint on Day 1 | Foundation |
| C4 | Claude hallucination (fabricated open loops) | Evidence-first prompt: mandatory `verbatim_quote` field, explicit null-case | Memory extraction |
| C5 | iOS background audio suspension | `UIBackgroundModes: audio`, interruption handlers — test on real hardware | iOS audio |
| P3 | Privacy perception ("Am I being tracked?") | Plain-English explainer + legal review before pilot | Before pilot |

### HIGH — Causes rewrite or silent data loss

| ID | Pitfall | Prevention | Phase |
|----|---------|------------|-------|
| C1 | Audio chunk ordering / reconnection | Sequence numbers, `while` buffer loop, exponential backoff | Audio pipeline |
| C2 | Deepgram session management | Fresh token per session (TTL=3600), KeepAlive every 8s, explicit CloseStream | Transcription |
| C3 | Card/extraction path not split | Design async split before any extraction code | Before implementation |
| T1 | PII leaking through logs | `SanitisedLogger` wrapper before any transcript processing | Backend Phase 1 |
| C7 | Supabase connection exhaustion | Supavisor pooler (port 6543) from Day 1; batch utterances every 30s | Infrastructure |

### MODERATE — Kills pilot quality

| ID | Pitfall | Prevention | Phase |
|----|---------|------------|-------|
| P1 | Glance card information overload | Hard-code: Line 1 = name, Line 2 = one loop (≤8 words), Line 3 = one fact (≤8 words) | Card UX |
| P2 | Onboarding compound drop-off | Concierge onboarding; setup checklist screen; funnel instrumentation | Before pilot |
| O2 | Operator mode scale ceiling | Document 10-user hard limit; graduation criteria before cohort 2 | Operator mode |

---

## Phase Implications

**Suggested 7-phase structure:**

1. **Foundation** — DB schema + RLS + FastAPI auth + `GlassesService` protocol + `SanitisedLogger` + Supavisor. Pitfalls: C6, T1, C7.
2. **Audio Pipeline** — `TranscriptionService` + mock, FastAPI WebSocket, `PostProcessor` BackgroundTask, iOS `AudioStreamService` with reconnection. Pitfalls: C1, C2, C5, C4.
3. **Identity and Card Generation** — `CalendarService`, `IdentityResolver`, `CardService` pre-meeting (Haiku 4.5, < 3s), async split design. Pitfalls: C3, P1.
4. **Glasses Display** — `GlassesService` real implementation, Neural Band pinch flows, card display on hardware. **Research mandatory before coding** — Meta Toolkit API names must be confirmed. Pitfalls: C6 (real hardware).
5. **Operator Mode** — `/ws/operator` channel, `OperatorService`, iOS receiver, minimal operator dashboard. Pitfall: O2 (document scale limit).
6. **Offline Resilience** — SwiftData local cache, `SyncEngine`, background URLSession sync. Pitfall: C1 (circular buffer).
7. **Privacy and Pilot Prep** — Wipe flows, retention enforcement, consent onboarding, plain-English privacy explainer, setup checklist, funnel instrumentation, cost model, graduation criteria. Pitfalls: T2, P2, P3, O1. **Legal deliverable: two-party consent review.**

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack — iOS, Backend, Supabase | HIGH | Verified against official docs |
| Stack — Meta Toolkit | MEDIUM | v0.7 preview; API names provisional |
| Features — Competitive landscape | HIGH | 7 direct competitors surveyed |
| Features — Rapport differentiators | MEDIUM | Core hypothesis unvalidated; requires pilot |
| Architecture — Core patterns | HIGH | WebSocket + async queue + BackgroundTask solid |
| Pitfalls — Technical | HIGH | Verified against official docs and real incidents |
| Pitfalls — Privacy / trust | HIGH | Verified incidents (Humane, Limitless, Glass) |

**Gaps requiring action during planning:**
1. Meta Toolkit exact API names — Phase 4 research mandatory
2. Claude extraction prompt — iterative testing on sample transcripts before external testers
3. Two-party consent legal review — must confirm for all pilot locations before Phase 7
4. Cost model at p95 — build spreadsheet before provisioning Deepgram/Supabase/Fly.io
5. Hardware availability timeline — Phase 4 scheduling depends on physical Ray-Ban Display unit

---
*Synthesized: 2026-05-21*
