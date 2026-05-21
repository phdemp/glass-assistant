# Architecture Patterns

**Project:** Rapport (smart glasses conversation-memory app)
**Domain:** Wearable AI assistant with companion iOS app and cloud backend
**Researched:** 2026-05-21
**Overall confidence:** HIGH (core patterns), MEDIUM (Meta Toolkit specifics — API names are preview-only, confirm against developer.meta.com/wearables)

---

## System Overview

Three layers with clear ownership boundaries:

```
Meta Ray-Ban Display (glasses)
  - audio capture (mic)
  - glance card render (3-line, ~1-second display)
  - Neural Band pinch input (EMG → tag event)
  - communicates only through GlassesService protocol in iOS

iOS Companion App (Swift 6 / SwiftUI, iOS 17+)
  - GlassesService: wraps all Meta Toolkit calls
  - CalendarService: Google Calendar OAuth + polling
  - AudioStreamService: captures PCM → streams over WebSocket
  - IdentityResolver: calendar-first → spoken-name → manual tag
  - LocalStore: SwiftData encrypted cache
  - SyncEngine: background upload queue to backend
  - CardRenderer: composes 3-line strings from MemoryRecord
  - OperatorReceiver: receives operator-pushed cards via WebSocket

Python/FastAPI Backend
  - /ws/audio/{session_id}: WebSocket, receives PCM, relays to Deepgram
  - /ws/operator/{user_id}: WebSocket, operator pushes GlanceCard payloads
  - TranscriptionService: wraps Deepgram SDK — diarize=true streaming
  - SessionManager: tracks active sessions, accumulates transcript
  - PostProcessor: BackgroundTask → Claude analysis → MemoryRecord
  - PersonService: CRUD on Person + MemoryRecord in Supabase
  - CardService: queries MemoryRecord, formats GlanceCard payload
  - OperatorService: composes and routes operator-pushed cards
  - Supabase: Postgres + Auth + RLS
```

---

## Component Boundaries and Data Flow

### Rule: One direction of dependency per boundary

```
Glasses hardware
    ↕ (GlassesService protocol only)
iOS App internals
    ↓ (HTTPS / WebSocket, never direct DB access)
FastAPI Backend
    ↓ (Supabase client SDK, RLS-enforced)
Supabase Postgres
```

The iOS app never queries Supabase directly. It talks to the FastAPI backend only. This preserves the backend as the single source of truth for authorization, quota, and privacy enforcement (data wipe, retention).

### What Each Component Owns

| Component | Owns | Never Touches |
|-----------|------|---------------|
| GlassesService.swift | All Meta Toolkit types and constants | Business logic, network calls |
| TranscriptionService.py | All Deepgram SDK types | Claude, Supabase |
| PostProcessor.py | Claude API calls, MemoryRecord assembly | Audio bytes, Deepgram |
| LocalStore (SwiftData) | Offline-safe copies of GlanceCard + pending sessions | Raw audio bytes |
| SyncEngine.swift | Upload queue, retry, conflict resolution | Card render logic |

---

## Audio Pipeline Architecture

### Capture → Stream → Transcribe → Analyze → Store

```
[Glasses mic]
    ↓ AVAudioSession (glasses mic input via Meta Toolkit)
[AVAudioEngine tap] — iOS, continuous
    ↓ AVAudioConverter → PCM Int16, 16 kHz, mono
[AudioStreamService] — 100 ms chunks = ~3,200 bytes per chunk
    ↓ WebSocket binary frames (URLSessionWebSocketTask)
[FastAPI /ws/audio/{session_id}]
    ↓ receive_bytes() → forward bytes
[Deepgram LiveTranscription WebSocket]
    ↓ diarize=true, model=nova-2, encoding=linear16, sample_rate=16000
[Deepgram transcript callbacks]
    — is_final=false: discard (interim hypothesis)
    — is_final=true: append to session transcript buffer
        with speaker label (Speaker:0, Speaker:1)
[SessionManager] — accumulates final utterances per session_id
    ↓ on session close (pinch-end or app backgrounding)
[BackgroundTask: PostProcessor]
    ↓ full transcript + speaker labels → Claude Sonnet 4.6
    ↓ structured output (JSON schema): summary, open_loops[], human_facts[]
[PersonService] → upsert MemoryRecord in Supabase
    ↓ raw audio bytes NEVER persisted — discarded after forwarding
```

### Chunk Size Rationale

**100 ms chunks** at 16 kHz mono Int16 = 3,200 bytes. This is the industry standard for streaming ASR (confirmed across Deepgram docs and production deployments). Under degraded network conditions, adaptive systems extend to 200 ms (6,400 bytes) to reduce packet overhead — iOS can detect network quality via `NWPathMonitor` and adjust chunk accumulation before dispatch.

### Deepgram Streaming Parameters

```python
options = LiveOptions(
    model="nova-2",
    language="en-US",
    encoding="linear16",
    sample_rate=16000,
    channels=1,
    diarize=True,       # diarize_model= is NOT accepted on streaming (returns 400)
    punctuate=True,
    interim_results=True,
    utterance_end_ms=1000,
)
```

Note: `diarize=True` on streaming routes to the v1 streaming diarizer. `speaker_confidence` is NOT returned on streaming — only the numeric `speaker` field (0, 1, 2…).

### Error Recovery and Reconnection

**iOS side (AudioStreamService):**

```
Connection drop detected (URLSessionWebSocketTask error)
    → pause chunk dispatch
    → start local circular buffer (retain last 5 seconds of audio
      = ~240 KB at 16kHz mono Int16)
    → exponential backoff reconnect: 0.5s → 1s → 2s → 4s → 8s → 30s cap
      with ±25% jitter to prevent synchronized retry storms
    → on reconnect: send session_id + resume_offset header
    → replay buffered audio (5-second window)
    → resume live dispatch
```

**Backend side (SessionManager):**

```
On new WebSocket connection with matching session_id:
    → look up existing session in memory
    → accept replayed audio (Deepgram handles duplicate detection
      via its own deduplication)
    → if session_id unknown (server restart): create new session,
      log discontinuity — transcript will have a gap
```

**Deepgram connection from backend:**

```
Keep-alive ping every 10 seconds (Deepgram requirement — connection
closes after ~12 seconds of no audio data)
On disconnect from Deepgram:
    → queue incoming iOS audio in memory (ring buffer, max 30 seconds)
    → reconnect to Deepgram with same parameters
    → flush buffer to new connection
```

---

## Identity Resolution Pipeline

### Design Principle

No biometric identity, ever (Privacy Charter). Identity is always consent-based and human-confirmable.

### Three-tier cascade

```
Tier 1: Calendar-first (highest confidence)
    Source: Google Calendar event attendees list
    Trigger: upcoming meeting detected (T-5 minutes window)
    Process:
        CalendarService fetches events for next 2 hours
        For each event: extract attendees (name + email)
        Match email domain against known Person.email in Supabase
        Match displayName against Person.display_name (exact first, then
          normalized: lowercase, strip punctuation, Levenshtein ≤ 2)
        On match: pre-load MemoryRecord → queue GlanceCard
        On no match: create stub Person (name from calendar, no memory)
    Confidence: HIGH (email is authoritative identifier)
    Failure mode: attendee list empty or all-domain aliases

Tier 2: Spoken name (medium confidence)
    Source: Deepgram transcript, real-time utterance scanning
    Trigger: session active + unresolved participants
    Process:
        PostProcessor scans transcript for name introduction patterns:
          "I'm [Name]", "My name is [Name]", "Hi [Name]"
        Claude Haiku 4.5 (fast, cheap) extracts candidate names
          with output_format: {spoken_names: [{name, speaker_id, offset_ms}]}
        Fuzzy-match candidates against Person.display_name
          (normalized Levenshtein ≤ 2, phonetic fallback via double-metaphone)
        On match above threshold: link speaker_id → person_id
        On ambiguous match: defer to Tier 3 (manual)
    Confidence: MEDIUM (names are common, matching is approximate)
    Failure mode: names not spoken, noisy audio, common names

Tier 3: Manual pinch-tag (explicit, always available)
    Source: Neural Band pinch gesture → GlassesService event
    Trigger: user performs pinch while unresolved participant is speaking
    Process:
        GlassesService emits PinchTagEvent with timestamp
        iOS shows disambiguation prompt (list of unresolved participants
          from active calendar event, or free-text search)
        User selects or types name
        iOS maps speaker_id → person_id, syncs to backend
    Confidence: HIGHEST (explicit user action)
    Failure mode: user does not initiate

Resolution state machine:
    UNRESOLVED → (calendar match) → CALENDAR_RESOLVED
    UNRESOLVED → (spoken match) → SPOKEN_RESOLVED (pending confirmation)
    UNRESOLVED / SPOKEN_RESOLVED → (pinch tag) → MANUALLY_RESOLVED
    Any state → (post-meeting review) → CONFIRMED
```

### Identity data never includes biometrics

The `Person` entity stores: display_name, email (optional), notes. No photos, voice prints, or any derived biometric signal.

---

## Card Generation Pipeline

### Two latency budgets

| Pipeline | Trigger | Target latency | Model |
|----------|---------|----------------|-------|
| Pre-meeting card | CalendarService detects T-5 min meeting | < 3 seconds end-to-end | Claude Haiku 4.5 (fast) |
| Post-meeting memory | Session closes (pinch-end or app background) | < 5 minutes acceptable | Claude Sonnet 4.6 (quality) |

### Pre-meeting card (real-time budget)

```
CalendarService (iOS, polling every 60s or push via EventKit)
    → detects meeting starting in ≤ 5 minutes
    → for each attendee: fetch person_id
    → GET /api/cards/{person_id}?context=pre_meeting
Backend CardService:
    → query PersonService: latest MemoryRecord for person_id
    → if no memory: return stub card (name only, "First meeting")
    → if memory exists:
        → select top open_loop (most recent unresolved)
        → select top human_fact (most recent, highest relevance_score)
        → Claude Haiku 4.5: compress to 3 lines ≤ 35 chars each
          output_format: {line1: str, line2: str, line3: str}
        → cache result (TTL 5 minutes, person_id + meeting_id key)
    → return GlanceCard payload to iOS
iOS CardRenderer:
    → format 3-line string for GlassesService.showCard()
    → GlassesService calls Meta Toolkit display API
    → card auto-fades per Toolkit default (~1 second visible)
```

### Post-meeting memory record (batch budget)

```
Session closes → PostProcessor BackgroundTask enqueued
    → fetch full transcript from SessionManager (final utterances only)
    → resolve speaker_ids to person_ids (via IdentityResolver state)
    → Claude Sonnet 4.6 structured output call:
        prompt: "Analyze this conversation transcript. Extract..."
        output_format: {
            summary: str (2-3 sentences),
            open_loops: [{text, person_id, status}],
            human_facts: [{text, person_id, relevance_score}],
            sentiment: "positive"|"neutral"|"negative"
        }
    → PersonService.upsert_memory_record(person_id, record)
    → Supabase: INSERT into memory_records, upsert open_loops, human_facts
    → discard raw transcript from memory (privacy — derived data only)
    → notify iOS via /ws/operator channel (or push notification):
        "Memory saved for [meeting name]"
```

---

## Operator Mode Architecture (Wizard-of-Oz)

### Purpose

The operator (human pilot) composes a GlanceCard manually and pushes it to a specific tester's glasses. This validates card content value before trusting the automated pipeline.

### Transport choice: Persistent WebSocket (not polling)

Polling (every N seconds) would work but introduces latency (up to N seconds) and doesn't scale well if operators push time-sensitive cards mid-conversation. SSE is one-way server-to-client only, which fits this use case — but WebSocket is already established for the audio pipeline, so reusing the same infrastructure lowers operational complexity.

**Decision: WebSocket push on a separate `/ws/operator/{user_id}` channel.**

```
Operator Dashboard (web UI, internal tool)
    → POST /api/operator/push-card
      body: {user_id, line1, line2, line3, expires_at}
    → OperatorService validates operator JWT (service role)
    → looks up active iOS connection for user_id
      (stored in in-memory map: user_id → WebSocket connection)
    → sends GlanceCard JSON over user's operator WebSocket channel

iOS OperatorReceiver
    → maintains persistent WebSocket to /ws/operator/{user_id}
    → on message received: parse GlanceCard payload
    → pass to GlassesService.showCard()
    → acknowledge receipt: send {"ack": card_id}
    → if glasses not connected: queue card in LocalStore
      (deliver on next glasses reconnect, if not expired)
```

### Connection management for operator channel

```
iOS reconnection: same exponential backoff pattern as audio WebSocket
    → on reconnect: send {"last_card_id": id} header
    → backend replays any unacknowledged cards (expires_at not past)

Backend routing table:
    user_id → WebSocket connection object (FastAPI in-memory dict)
    Problem: single-instance only — acceptable for ≤100 tester pilot
    Future: Redis pub/sub if multi-instance needed
```

### Operator Dashboard (minimal v0.1)

- Internal web page (not public-facing)
- Auth: Supabase service role JWT (not user-facing auth)
- Fields: select tester (dropdown of user_ids), 3 text fields, expiry
- Shows: delivery acknowledgment status per card

---

## Data Model Design

### Entities and Relationships

```
User (Supabase Auth)
  id: uuid (auth.users.id)
  email: text
  created_at: timestamptz

Person
  id: uuid PK
  user_id: uuid FK → auth.users.id  (RLS: user can only see their own)
  display_name: text NOT NULL
  email: text (nullable — not always known)
  notes: text (nullable — free-form human note)
  identity_source: enum (calendar, spoken, manual)
  identity_confidence: enum (high, medium, low)
  created_at: timestamptz
  updated_at: timestamptz
  deleted_at: timestamptz (soft delete)

Meeting
  id: uuid PK
  user_id: uuid FK → auth.users.id
  calendar_event_id: text (Google Calendar event ID, nullable)
  title: text (nullable)
  started_at: timestamptz
  ended_at: timestamptz (nullable — set on session close)
  created_at: timestamptz

Session
  id: uuid PK
  user_id: uuid FK → auth.users.id
  meeting_id: uuid FK → meetings.id (nullable — not all sessions map to calendar)
  started_at: timestamptz
  ended_at: timestamptz (nullable)
  pinch_start: boolean DEFAULT false
  status: enum (active, processing, complete, failed)
  created_at: timestamptz

MeetingParticipant  (join table: Meeting ↔ Person)
  meeting_id: uuid FK → meetings.id
  person_id: uuid FK → persons.id
  speaker_label: integer (nullable — Deepgram speaker 0, 1, 2…)
  identity_source: enum (calendar, spoken, manual)
  PRIMARY KEY (meeting_id, person_id)

MemoryRecord
  id: uuid PK
  user_id: uuid FK → auth.users.id
  person_id: uuid FK → persons.id
  session_id: uuid FK → sessions.id
  summary: text
  sentiment: text (positive, neutral, negative)
  created_at: timestamptz
  updated_at: timestamptz

OpenLoop
  id: uuid PK
  user_id: uuid FK → auth.users.id
  memory_record_id: uuid FK → memory_records.id
  person_id: uuid FK → persons.id (denormalized for query convenience)
  text: text NOT NULL
  status: enum (open, closed, snoozed) DEFAULT open
  created_at: timestamptz
  resolved_at: timestamptz (nullable)

HumanFact
  id: uuid PK
  user_id: uuid FK → auth.users.id
  memory_record_id: uuid FK → memory_records.id
  person_id: uuid FK → persons.id (denormalized)
  text: text NOT NULL
  relevance_score: float (0.0–1.0, set by Claude)
  created_at: timestamptz

GlanceCard
  id: uuid PK
  user_id: uuid FK → auth.users.id
  person_id: uuid FK → persons.id (nullable — operator cards may be generic)
  meeting_id: uuid FK → meetings.id (nullable)
  line1: text NOT NULL  (≤ 35 chars)
  line2: text NOT NULL  (≤ 35 chars)
  line3: text NOT NULL  (≤ 35 chars)
  source: enum (automated, operator)
  operator_id: text (nullable — operator user who pushed it)
  expires_at: timestamptz (nullable)
  delivered_at: timestamptz (nullable — set when iOS acks)
  created_at: timestamptz
```

### Relationships diagram

```
User ──< Person ──< MemoryRecord ──< OpenLoop
                                 ──< HumanFact
     ──< Meeting ──< MeetingParticipant >── Person
     ──< Session ──> Meeting (optional)
     ──< GlanceCard ──> Person (optional)
```

### RLS Policy pattern

Every table has `user_id`. Standard RLS:

```sql
-- Example for persons table (replicate pattern for all tables)
ALTER TABLE persons ENABLE ROW LEVEL SECURITY;

CREATE POLICY "users_own_persons" ON persons
  FOR ALL
  USING (user_id = auth.uid())
  WITH CHECK (user_id = auth.uid());
```

Service role (backend with `SUPABASE_SERVICE_KEY`) bypasses RLS for admin operations (data wipe, operator card delivery). User-facing API routes use the user's JWT — never the service key.

### Indexes (critical for RLS performance)

```sql
CREATE INDEX ON persons (user_id);
CREATE INDEX ON memory_records (person_id, created_at DESC);
CREATE INDEX ON open_loops (person_id, status);
CREATE INDEX ON human_facts (person_id, relevance_score DESC);
CREATE INDEX ON glance_cards (user_id, delivered_at) WHERE delivered_at IS NULL;
```

---

## Offline / Sync Strategy

### What to cache locally (SwiftData)

| Entity | Cache? | Rationale |
|--------|--------|-----------|
| Person (stub) | YES | Name display works offline; minimum fields only |
| GlanceCard (last N per person) | YES | Display works without backend |
| OpenLoop (open only) | YES | Card content needs it |
| HumanFact (top 2 per person) | YES | Card content needs it |
| Session (pending upload) | YES | Session metadata while streaming fails |
| MemoryRecord | NO | Too large; fetch on demand |
| Raw audio bytes | NEVER | Privacy; transient only |

### SyncStatus enum (on every cached entity)

```swift
enum SyncStatus {
    case synced
    case pendingCreate
    case pendingUpdate
    case pendingDelete
    case failed(retryCount: Int, lastAttempt: Date)
}
```

### Sync engine behavior

```
Foreground: sync on app launch, after session close, on network change
Background: URLSession background task (timeoutIntervalForResource = 24h)
    → system manages retry automatically for background sessions

On network restore:
    1. Pull: GET /api/persons?updated_since={lastSyncAt}
       → compare updated_at timestamps
       → remote newer: overwrite local (last-write-wins)
       → local newer: re-upload (POST/PATCH)
       → remote missing + local pendingCreate: send create
    2. Push: iterate pendingCreate / pendingUpdate / pendingDelete
       → on 2xx: mark synced, update updatedAt
       → on 409 conflict: compare timestamps, resolve, retry
       → on 5xx: increment retryCount, schedule backoff retry
    3. Soft deletes: local deletedAt set immediately (feels instant)
       → backend DELETE call in sync queue
       → cascade handled server-side via Supabase ON DELETE CASCADE

Conflict resolution: timestamp last-write-wins
    → ties (same updatedAt, different content): server wins
    → rationale: only one device per user (iOS only), so conflicts
      are rare (only app-crash during sync); server version is safer
```

### What never leaves the device

Raw audio bytes are processed in memory and streamed directly over the WebSocket. They are never written to SwiftData, the file system, or any upload queue. If the WebSocket is down during capture, the audio is dropped (post-meeting analysis requires transcription; there is no offline fallback for audio capture).

---

## Interface Boundaries

### GlassesService protocol (Swift)

All Meta Toolkit types are confined here. The rest of the app never imports the Toolkit directly.

```swift
// GlassesService.swift
protocol GlassesService {
    // Display
    func showCard(_ card: GlanceCardContent) async throws
    func dismissCard() async throws

    // Audio
    func startAudioCapture() async throws -> AsyncStream<AudioChunk>
    func stopAudioCapture() async throws

    // Input
    var pinchEvents: AsyncStream<PinchEvent> { get }

    // Connection
    var connectionState: AsyncStream<GlassesConnectionState> { get }
    func connect() async throws
    func disconnect() async
}

// Our types — Toolkit types never cross this boundary
struct GlanceCardContent {
    let line1: String  // ≤ 35 chars
    let line2: String
    let line3: String
}

struct AudioChunk {
    let data: Data        // PCM Int16, 16 kHz, mono
    let timestamp: Date
    let sequenceNumber: UInt64
}

struct PinchEvent {
    let timestamp: Date
    let hand: Hand        // enum, not Toolkit type
}

// MockGlassesService (for development without hardware)
final class MockGlassesService: GlassesService { ... }
```

### TranscriptionService abstraction (Python)

```python
# transcription.py
from abc import ABC, abstractmethod
from typing import AsyncIterator
from dataclasses import dataclass

@dataclass
class TranscriptUtterance:
    text: str
    speaker_id: int
    start_ms: int
    end_ms: int
    is_final: bool

class TranscriptionService(ABC):
    @abstractmethod
    async def stream(
        self, audio_chunks: AsyncIterator[bytes]
    ) -> AsyncIterator[TranscriptUtterance]:
        ...

class DeepgramTranscriptionService(TranscriptionService):
    # All deepgram-sdk types stay inside this class
    ...

class MockTranscriptionService(TranscriptionService):
    # For testing without Deepgram
    ...
```

### CalendarService protocol (Swift)

```swift
protocol CalendarService {
    func upcomingMeetings(within minutes: Int) async throws -> [Meeting]
    func attendees(for meetingId: String) async throws -> [CalendarAttendee]
    func requestAccess() async throws
}

struct CalendarAttendee {
    let name: String
    let email: String?
}
```

---

## Suggested Build Order

Components are ordered by dependency — each component can only be built after its dependencies exist.

### Phase 1: Core data and backend skeleton

1. Supabase schema + RLS policies
   - All tables, indexes, policies
   - Service key + user JWT setup
2. FastAPI skeleton + auth middleware
   - JWT verification via Supabase public key
   - Health check endpoint
3. PersonService + CardService (CRUD)
   - `/api/persons`, `/api/cards/{person_id}`
   - Unit tests against local Supabase

### Phase 2: Audio pipeline

4. TranscriptionService (Deepgram) + MockTranscriptionService
   - Test mock first: verify interface works end-to-end
5. FastAPI `/ws/audio/{session_id}` WebSocket endpoint
   - Accept binary frames, relay to TranscriptionService
   - Accumulate final utterances in SessionManager
6. PostProcessor BackgroundTask
   - Claude Sonnet 4.6 structured output for MemoryRecord
   - PersonService.upsert_memory_record
7. iOS AudioStreamService (MockGlassesService audio)
   - AVAudioEngine → PCM Int16 16kHz mono
   - URLSessionWebSocketTask, 100ms chunks
   - Reconnection + buffer replay

### Phase 3: Identity and cards

8. CalendarService (iOS)
   - Google OAuth, EventKit, attendee extraction
9. IdentityResolver (iOS + backend)
   - Calendar-first matching (email lookup)
   - Stub person creation
10. CardService pre-meeting card endpoint
    - Claude Haiku 4.5 3-line compression
    - Response caching

### Phase 4: Glasses display (requires hardware or Mock Device Kit)

11. GlassesService (MockGlassesService first, then real)
    - showCard, startAudioCapture, pinchEvents
    - All Toolkit calls behind protocol
12. Neural Band pinch → manual tag flow
    - PinchEvent → disambiguation UI → speaker_id → person_id

### Phase 5: Operator mode

13. Operator WebSocket channel `/ws/operator/{user_id}`
14. OperatorService + in-memory routing table
15. iOS OperatorReceiver + queue for undelivered cards
16. Operator Dashboard (minimal internal web page)

### Phase 6: Offline resilience

17. SwiftData local cache schema (mirrors backend entities)
18. SyncEngine with SyncStatus state machine
19. Background URLSession sync task
20. Conflict resolution (timestamp last-write-wins)

### Phase 7: Privacy and data management

21. Per-person data wipe (cascade delete via Supabase FK)
22. Global data wipe endpoint
23. Retention enforcement (cron: delete records > 12 months)
24. Audit: verify no PII in logs (ID-only logging)

---

## Scalability Notes (Pilot vs Future)

| Concern | At 10 testers (pilot) | At 1,000 users (future) |
|---------|----------------------|------------------------|
| WebSocket routing (operator) | In-memory dict, single instance | Redis pub/sub across instances |
| Background task queue | FastAPI BackgroundTasks (fire-and-forget) | ARQ + Redis for durability/retry |
| Deepgram concurrency | 1 connection per active session | Connection pooling, rate limit monitoring |
| Card cache | Per-request, no shared cache | Redis with TTL, shared across instances |
| Supabase | Single project, RLS | Read replicas if needed |
| Backend hosting | Fly.io single machine | Fly.io multi-region |

For the 5–10 tester pilot, FastAPI BackgroundTasks (not Celery/ARQ) is the right choice — adding Redis for a pilot introduces operational overhead without benefit. If the pipeline proves reliable, upgrade to ARQ before scaling past ~50 concurrent sessions.

---

## Critical Architecture Decisions

| Decision | Rationale |
|----------|-----------|
| iOS → Backend → Supabase (never iOS → Supabase directly) | Single enforcement point for auth, privacy, data wipe |
| All Toolkit calls behind GlassesService protocol | Toolkit API names are preview (May 2026) — isolate blast radius of API changes |
| diarize=true (not diarize_model=) for streaming | diarize_model= returns HTTP 400 on streaming; streaming uses v1 diarizer only |
| 100ms audio chunks (adaptive to 200ms) | Optimal for Deepgram latency; adaptive reduces packet overhead on poor networks |
| Operator mode via WebSocket (not polling) | < 1 second delivery vs up to N seconds for polling; reuses established infrastructure |
| Post-meeting analysis only (not real-time) | Simplifies v0.1 scope; real-time analysis requires speaker resolution mid-stream (deferred) |
| FastAPI BackgroundTasks (not Celery) for pilot | Zero additional infrastructure; acceptable for ≤10 concurrent sessions |
| SwiftData local cache (not Core Data) | iOS 17+ required; SwiftData is simpler, integrates with Swift concurrency natively |
| Timestamp last-write-wins conflict resolution | Single-device-per-user (iOS only) makes true conflicts rare; simple and reliable |
| Soft deletes everywhere | Supports data wipe audit trail; accidental delete recovery during pilot |

---

## Sources

- [Deepgram: Speaker Diarization (streaming: diarize=true, not diarize_model)](https://developers.deepgram.com/docs/diarization)
- [Deepgram: Live Transcription with FastAPI (dual WebSocket relay pattern)](https://deepgram.com/learn/live-transcription-fastapi)
- [WebSocket Reconnection: State Sync and Recovery Guide](https://websocket.org/guides/reconnection/)
- [SwiftData + Supabase: Local-First Architecture](https://medium.com/@mabuex/local-first-with-swiftdata-and-supabase-434b0a473dd6)
- [Supabase: Row Level Security docs](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [AVAudioEngine: Record, Compress and Stream Audio on iOS](https://arvindhsukumar.medium.com/using-avaudioengine-to-record-compress-and-stream-audio-on-ios-48dfee09fde4)
- [Claude API: Structured Outputs (generally available, no beta header needed)](https://platform.claude.com/docs/en/build-with-claude/structured-outputs)
- [FastAPI: Background Tasks](https://fastapi.tiangolo.com/tutorial/background-tasks/)
- [FastAPI: WebSockets](https://fastapi.tiangolo.com/advanced/websockets/)
- [URLSession Background Upload Patterns (Apple Developer Forums)](https://developer.apple.com/forums/thread/121487)
