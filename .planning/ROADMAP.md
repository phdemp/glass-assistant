# Rapport — Roadmap

## Milestone 1: v0.1 Pilot

**Goal:** 5–10 pilot testers can connect calendar + glasses, get a calendar-triggered card before a meeting, and have a usable memory record after it — and the operator can send a manual card.

---

## Phases

- [ ] **Phase 1: Foundation** - Infra, protocol boundaries, safety wiring — the bedrock every later phase builds on
- [ ] **Phase 2: Auth & Person Management** - Users can sign in, connect Google Calendar, and manage person records
- [ ] **Phase 3: Audio Pipeline** - Users can start/stop a session and have audio streamed, transcribed, and transcript stored (raw audio discarded)
- [ ] **Phase 4: Memory & Card Generation** - Post-meeting extraction runs and pre-meeting card path serves glance-card data (separate async/sync paths designed and wired)
- [ ] **Phase 5: Glasses Display** - Card renders on real hardware; Neural Band pinch starts/stops sessions
- [ ] **Phase 6: Operator Mode** - Operator can compose and push a card to any tester's glasses (Wizard-of-Oz pilot validation)
- [ ] **Phase 7: Privacy & Pilot Prep** - Wipe flows, retention settings, consent onboarding, plain-English privacy explainer — pilot is legally and ethically launchable

---

## Phase Details

### Phase 1: Foundation
**Goal:** The project skeleton is safe to build on — DB schema and RLS exist, the GlassesService protocol boundary isolates all Toolkit types, SanitisedLogger is in place before any transcript touches a log line, and Supavisor pooler is the only DB connection path.
**Mode:** mvp
**Depends on:** Nothing (first phase)
**Requirements:** (no v1 requirements directly delivered — prerequisite infrastructure)
**Success Criteria:**
1. A backend developer can write a FastAPI endpoint that reads/writes to Supabase and it routes through Supavisor (port 6543) — a direct port-5432 connection is refused or blocked by config.
2. Any code that imports Meta Toolkit types compiles only inside `GlassesService.swift`; a CI lint rule flags Toolkit imports outside that file.
3. A log line emitted during transcript processing contains no names, transcript text, or audio data — only IDs and event types — confirmed by reading actual log output.
4. The DB schema (`persons`, `memory_records`, `open_loops`, `human_facts`, `meetings`, `sessions`, `glance_cards`) is applied in Supabase with RLS policies that restrict every row to `auth.uid()`.
**Plans:** TBD

---

### Phase 2: Auth & Person Management
**Goal:** A tester can create an account, sign in, connect their Google Calendar, disconnect it, and manage person records — the identity and calendar foundation that everything else depends on.
**Mode:** mvp
**Depends on:** Phase 1
**Requirements:** AUTH-01, AUTH-02, AUTH-03, PERS-01, PERS-02
**Success Criteria:**
1. A new tester can sign up with email/password, receive a confirmation, and sign in from a cold app launch.
2. A signed-in tester can tap "Connect Google Calendar," complete the OAuth2 flow, and see their calendar connected — and can disconnect it from the same settings screen.
3. A tester can create a Person record with a name (and optional notes) and see that person listed in the app.
4. A tester can tap a Person and see their memory record view — even when no memory exists yet (graceful empty state, not a crash).
**Plans:** TBD
**UI hint:** yes

---

### Phase 3: Audio Pipeline
**Goal:** A tester can start and stop a conversation session (via in-app button) and have audio streamed from the glasses mic to the backend, transcribed by Deepgram with speaker labels, and the raw audio discarded — leaving only the transcript.
**Mode:** mvp
**Depends on:** Phase 2
**Requirements:** AUDI-01, AUDI-02, AUDI-03, AUDI-04
**Success Criteria:**
1. A tester presses "Start Session" in the app and audio begins streaming to the backend over WebSocket; the session appears as active in the app.
2. A tester presses "Stop Session" and the backend receives a clean CloseStream signal; the session transitions to a closed state.
3. After a session closes, a speaker-labeled transcript is present in the backend (Deepgram diarization output visible in structured form); the raw audio file does not exist in storage.
4. If the WebSocket connection drops mid-session, the iOS client reconnects automatically with sequence numbers intact (no transcript gap in the reconnected segment).
**Plans:** TBD

---

### Phase 4: Memory & Card Generation
**Goal:** After a session closes, Claude automatically extracts a memory record (summary, open loops with verbatim evidence, human facts) stored per-person in Supabase; and the pre-meeting card path can serve a 3-line card from stored records in under 3 seconds — on entirely separate async/sync infrastructure paths.
**Mode:** mvp
**Depends on:** Phase 3
**Requirements:** MEET-01, MEET-02, MEM-01, MEM-02
**Success Criteria:**
1. After a session closes, a memory record (summary, at least one open loop with a `verbatim_quote`, at least one human fact) is written to Supabase within 5 minutes and is visible on the person's record in the app.
2. When a calendar meeting starts in under 5 minutes and an attendee has a memory record, the pre-meeting card path returns a 3-line card payload to the iOS client in under 3 seconds (Haiku 4.5 path).
3. The post-meeting extraction (Sonnet 4.6) runs as an async background task completely independent of the card-serving path — killing or delaying extraction does not block or degrade card delivery.
4. A fabricated open loop (one with no `verbatim_quote` from the transcript) is rejected by the extraction pipeline and does not appear in the memory record.
5. The app detects upcoming calendar meetings and their attendees — meeting names and attendee identities are resolved from the connected Google Calendar.
**Plans:** TBD

---

### Phase 5: Glasses Display
**Goal:** A card renders on the Ray-Ban Display hardware — 3 lines, auto-fades after ~1 second — triggered by calendar detection or Neural Band pinch; empty-state handled gracefully.

**Note — Research mandatory before coding:** Meta Toolkit v0.7 API names are provisional (opened May 2026). Before writing any `GlassesService` real implementation code, a research agent run must confirm exact API names against `developer.meta.com/wearables`. Do not assume names from the Mock Device Kit are stable. Schedule this phase around hardware availability (Ray-Ban Display units are supply-constrained, US-only).
**Mode:** mvp
**Depends on:** Phase 4
**Requirements:** CARD-01, CARD-02, CARD-03
**Success Criteria:**
1. A tester wearing the Ray-Ban Display receives a 3-line card (Line 1 = name, Line 2 = one open loop ≤ 8 words, Line 3 = one human fact ≤ 8 words) on the glasses display — verified on real hardware, not the simulator.
2. The card auto-fades from the display after approximately 1 second without any user action required.
3. When a person has no memory record yet, the glasses show a name-only card (no placeholder text on Lines 2–3) — verified on real hardware.
4. A Neural Band pinch starts a conversation session; a second pinch stops it — verified on real hardware with the iOS app in the background.
5. iOS background audio entitlement (`UIBackgroundModes: audio`) is confirmed working on real hardware — audio continues streaming when the app is backgrounded.
**Plans:** TBD
**UI hint:** yes

---

### Phase 6: Operator Mode
**Goal:** The operator can compose a card payload (name, loop text, fact text) in a dashboard and push it to a specific tester's glasses — the tester's display shows it in the same format as an automated card, validating card value before the full automated pipeline is trusted.

**Scale limit (document explicitly):** Operator mode is a Wizard-of-Oz validation tool for 10 testers maximum. It is not a scalable card delivery system. Graduation criteria (when the automated pipeline is trusted enough to replace it) must be agreed before onboarding a second tester cohort.
**Mode:** mvp
**Depends on:** Phase 5
**Requirements:** OPER-01, OPER-02
**Success Criteria:**
1. The operator opens the dashboard, selects a tester, fills in name/loop/fact fields, and sends — the tester's glasses display the card within 5 seconds.
2. The card the tester sees is visually identical to an automated card: 3 lines, same fade timing.
3. The operator dashboard shows delivery confirmation (card was received by the tester's device).
**Plans:** TBD
**UI hint:** yes

---

### Phase 7: Privacy & Pilot Prep
**Goal:** Testers can wipe any person or their full store, configure data retention, and opt in to session recording per person; the pilot is launchable with a consent-first onboarding flow, a plain-English privacy explainer, and a two-party consent legal review complete.
**Mode:** mvp
**Depends on:** Phase 6
**Requirements:** PERS-03, PERS-04, PRIV-01, PRIV-02
**Success Criteria:**
1. A tester can tap "Delete [Person]" and all data for that person (memory records, open loops, human facts, session transcripts) is permanently removed — confirmed by checking the DB and finding no rows for that person under that user's `auth.uid()`.
2. A tester can trigger a full global wipe and all their Person records and associated data are deleted — the app returns to an empty state.
3. A tester can configure their data retention period (default 12 months) and the setting persists across app restarts.
4. Before any audio is captured for a person, the tester must explicitly toggle session recording on for that person (default off) — there is no path to capturing audio without this explicit opt-in.
5. A new tester completes consent-first onboarding (3 screens or fewer), sees the plain-English privacy explainer, and reaches the app's main screen — two-party consent legal review is complete for all pilot locations.
**Plans:** TBD
**UI hint:** yes

---

## Progress

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Foundation | 0/TBD | Not started | - |
| 2. Auth & Person Management | 0/TBD | Not started | - |
| 3. Audio Pipeline | 0/TBD | Not started | - |
| 4. Memory & Card Generation | 0/TBD | Not started | - |
| 5. Glasses Display | 0/TBD | Not started | - |
| 6. Operator Mode | 0/TBD | Not started | - |
| 7. Privacy & Pilot Prep | 0/TBD | Not started | - |
