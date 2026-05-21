# Requirements: Rapport

**Defined:** 2026-05-21
**Core Value:** The glance card appears at the right moment with the right context — automatically — so you never blank on who someone is or what you owe them.

## v1 Requirements

Requirements for the v0.1 pilot release.

### Authentication

- [ ] **AUTH-01**: User can sign up and authenticate with email/password via Supabase Auth
- [ ] **AUTH-02**: User can connect Google Calendar via OAuth2
- [ ] **AUTH-03**: User can disconnect Google Calendar

### Person Management

- [ ] **PERS-01**: User can create a Person record with name and optional notes
- [ ] **PERS-02**: User can view a Person's memory record (summary, open loops, human facts)
- [ ] **PERS-03**: User can delete a Person and all their associated data (per-person wipe)
- [ ] **PERS-04**: User can wipe all Person records and associated data globally

### Meeting Detection

- [ ] **MEET-01**: App detects upcoming calendar meetings and their attendees
- [ ] **MEET-02**: App triggers glance card generation and delivery approximately 5 minutes before a meeting starts

### Audio & Transcription

- [ ] **AUDI-01**: User can start a conversation session via Neural Band pinch or in-app button
- [ ] **AUDI-02**: User can stop/end a session via Neural Band pinch or in-app action
- [ ] **AUDI-03**: App streams audio from glasses mic to backend, which relays to Deepgram for speaker-labeled transcription
- [ ] **AUDI-04**: Raw audio is discarded after transcription and is not persisted to storage

### Memory & Intelligence

- [ ] **MEM-01**: After a session closes, Claude extracts a summary, open loops, and human facts from the transcript and stores them as a memory record
- [ ] **MEM-02**: Memory records are stored per-person in Supabase with row-level security enforcing user isolation

### Glance Card

- [ ] **CARD-01**: App renders a 3-line glance card on the glasses Display: Line 1 = name, Line 2 = one open loop (≤8 words), Line 3 = one human fact (≤8 words)
- [ ] **CARD-02**: Card auto-fades from the Display after approximately 1 second
- [ ] **CARD-03**: When no memory record exists yet, app shows a graceful empty-state card with name only (no placeholder lines)

### Operator Mode

- [ ] **OPER-01**: Operator can compose a card payload (name, loop text, fact text) and push it to a specific tester's glasses via operator dashboard
- [ ] **OPER-02**: Tester's glasses receive and display the operator-pushed card in the same format as an automated card

### Privacy & Settings

- [ ] **PRIV-01**: User can view and configure their data retention period (default 12 months)
- [ ] **PRIV-02**: User can toggle session recording on/off per person (default off — explicit opt-in required before any audio is captured)

## v2 Requirements

Deferred to future releases. Tracked but not in current roadmap.

### Intelligence Improvements

- **INTL-01**: Card content selection uses freshness signal (older facts deprioritized)
- **INTL-02**: Open loop resolution detection across meetings (mark loop as resolved when spoken)
- **INTL-03**: Live mid-conversation transcript analysis (real-time card updates, not just pre-meeting)

### Social & Sharing

- **SHAR-01**: Data export / portability (JSON export of all memory records)
- **SHAR-02**: Tester card feedback flow (thumbs up/down on received card from glasses)

### Platform

- **PLAT-01**: Android companion app
- **PLAT-02**: Microsoft/Outlook calendar integration
- **PLAT-03**: Conference / bulk-mode (multiple people in one meeting, multi-card management)

### Notifications

- **NOTF-01**: "Who haven't I seen in a while" reminder notification
- **NOTF-02**: Push notification when open loop is overdue

## Out of Scope

Explicitly excluded. Documented to prevent scope creep.

| Feature | Reason |
|---------|--------|
| Facial recognition or biometric identity | Out forever — Privacy Charter §2; also a surveillance perception problem |
| Always-on ambient audio capture | Legal risk (all-party consent states); social trust destruction |
| Voice-print / biometric identity matching | Out forever — Privacy Charter §2 |
| Sharing memory records with other users | Consent and trust boundary; deferred to future |
| Sentiment / relationship health scoring | Manipulative to founder/VC ICP; trust-destroying anti-feature |
| Relationship scoring or analytics | Same as above |
| Public App Store submission | Developer preview limits to ~100 testers; v0.1 is a pilot, not a launch |
| Android app | iOS-first for beachhead users |
| Microsoft/Outlook calendar | Google Calendar sufficient for v0.1 beachhead |
| Real-time (mid-conversation) AI analysis | Post-meeting only for v0.1; reduces scope and latency complexity |
| Custom Neural Band gestures | Meta Neural Band only supports predefined pinch/swipe in v0.7 SDK |
| Web app or Web Apps path for glasses | No microphone access on Web Apps path; native Toolkit only |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| AUTH-01 | Phase 2 | Pending |
| AUTH-02 | Phase 2 | Pending |
| AUTH-03 | Phase 2 | Pending |
| PERS-01 | Phase 2 | Pending |
| PERS-02 | Phase 2 | Pending |
| PERS-03 | Phase 7 | Pending |
| PERS-04 | Phase 7 | Pending |
| MEET-01 | Phase 4 | Pending |
| MEET-02 | Phase 4 | Pending |
| AUDI-01 | Phase 3 | Pending |
| AUDI-02 | Phase 3 | Pending |
| AUDI-03 | Phase 3 | Pending |
| AUDI-04 | Phase 3 | Pending |
| MEM-01 | Phase 4 | Pending |
| MEM-02 | Phase 4 | Pending |
| CARD-01 | Phase 5 | Pending |
| CARD-02 | Phase 5 | Pending |
| CARD-03 | Phase 5 | Pending |
| OPER-01 | Phase 6 | Pending |
| OPER-02 | Phase 6 | Pending |
| PRIV-01 | Phase 7 | Pending |
| PRIV-02 | Phase 7 | Pending |

**Coverage:**
- v1 requirements: 22 total
- Mapped to phases: 22 / 22
- Unmapped: 0

---
*Requirements defined: 2026-05-21*
*Last updated: 2026-05-21 — traceability complete after roadmap creation*
