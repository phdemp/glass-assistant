# Technology Stack: Rapport

**Project:** Rapport (conversation-memory layer for Meta Ray-Ban Display glasses)
**Researched:** 2026-05-21
**Overall Confidence:** MEDIUM-HIGH (Meta Toolkit is preview-stage; all other layers HIGH)

---

## Summary

Rapport has four distinct layers: an iOS companion app (SwiftUI), a Python backend
(FastAPI + WebSocket audio pipeline), the glasses integration layer (Meta Toolkit v0.7),
and shared infrastructure (Supabase + Fly.io). Each layer has a stable, well-supported
stack except the Meta Toolkit, which is a May 2026 developer preview at v0.7 — treat
all Toolkit API names as provisional until confirmed against
`wearables.developer.meta.com/docs`.

---

## Layer 1: iOS App (Swift 6 / SwiftUI / iOS 17+)

### Core Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| Swift | 6 | Language | Strict concurrency safety; eliminates data-race bugs in audio pipelines |
| SwiftUI | iOS 17+ | UI framework | `@Observable` macro replaces `ObservableObject`; cleaner than Combine chains |
| Xcode | 16+ | Build toolchain | Required for Swift 6 language mode; ships swift-format in toolchain |

**Do NOT use:** UIKit for new views. Do not mix `@ObservedObject` patterns with `@Observable` — they have incompatible init semantics and will cause state loss bugs. See Jesse Squires' analysis (2024-09-09).

### State Management

Use the iOS 17 `@Observable` macro throughout. No third-party state management library needed.

```swift
// Correct: iOS 17+ pattern
@Observable
final class ConversationSession {
    var isRecording = false
    var currentCard: GlanceCard?
}

// In views: inject via @State (owned) or @Environment (shared)
// Use @Bindable for two-way binding to @Observable models
```

**Do NOT use:** `ObservableObject` + `@Published`, `@StateObject`, `@EnvironmentObject`, or Combine
`PassthroughSubject` for simple state. These are the pre-iOS 17 pattern; mixing them with
`@Observable` causes double-render bugs.

Confidence: HIGH — Apple's own migration guide and multiple 2025 sources confirm.

### WebSocket (Audio Streaming to Backend)

**Recommendation: `URLSessionWebSocketTask` (Apple native, zero dependencies)**

| Technology | Package | Why |
|------------|---------|-----|
| URLSessionWebSocketTask | Foundation (built-in) | RFC 6455 compliant; no binary size increase; TLS handled by URLSession |

Usage notes:
- Use `.receive()` in a recursive async loop — it does NOT auto-re-arm; you must call
  `receive()` again after each message.
- Send audio as `.data(Data)` frames, not `.string()` — binary frames are significantly
  more efficient for raw PCM or Opus bytes.
- 20–40 ms audio chunks balance latency against per-frame overhead.

**Do NOT use:** Starscream. It existed to paper over URLSession's early WebSocket bugs
(pre-iOS 15). Those bugs are fixed. Adding Starscream as a dependency for an iOS 17+
project that will only ever hit one well-controlled server is unnecessary weight.

**Do NOT use:** Socket.IO or any socket.io-client-swift — it requires a Socket.IO
server, not a standard WebSocket server.

Confidence: HIGH — Apple docs + multiple 2024-2025 comparisons confirm URLSession is
production-ready for iOS 15+.

### Supabase (Auth + DB reads from iOS)

| Package | SPM URL | Version |
|---------|---------|---------|
| supabase-swift | `https://github.com/supabase/supabase-swift` | 2.46.0 (as of 2026-05-21) |

Installation: File → Add Package Dependencies → enter URL above → select "Up to Next
Major" from 2.46.0.

`SupabaseClient` is the single entry point for Auth, Postgres queries, Storage, and
Realtime. It manages JWT refresh and session persistence internally — do not build your
own token management layer.

For Google OAuth (required for Calendar access):

| Package | SPM URL | Version |
|---------|---------|---------|
| GoogleSignIn-iOS | `https://github.com/google/GoogleSignIn-iOS` | 9.1.0 (2026-04-23) |

Flow:
1. User taps "Sign in with Google" → GoogleSignIn presents OAuth sheet.
2. Exchange `GIDGoogleUser.serverAuthCode` for a Supabase session via
   `supabase.auth.signInWithIdToken(credentials:)`.
3. The Supabase session carries the Google OAuth scopes needed for Calendar API.

**Do NOT use:** CocoaPods for either package. Both ship a `Package.swift` with full SPM
support. CocoaPods adds build complexity with no benefit on Swift 6 / Xcode 16.

Confidence: HIGH — official Supabase docs + Swift Package Index confirm current versions.

### Networking (REST calls to backend)

Use `URLSession` with `async/await`. No Alamofire or Moya needed — they add indirection
without benefit for a project with one backend URL.

---

## Layer 2: Python Backend (FastAPI / WebSocket / Audio Pipeline)

### Project Setup

| Tool | Version | Purpose | Why |
|------|---------|---------|-----|
| `uv` | latest | Package + venv management | 10–100x faster than pip; lockfile (`uv.lock`) for reproducible deploys; officially recommended by FastAPI team |
| Python | 3.12 | Runtime | LTS-level stability; all target libraries support it; 3.13 is too new for production |
| `pyproject.toml` | — | Project manifest | PEP 517/518 standard; `uv` reads it natively |

```toml
[project]
name = "rapport-backend"
version = "0.1.0"
requires-python = ">=3.12"
dependencies = [
    "fastapi[standard]>=0.136.0",
    "uvicorn[standard]>=0.42.0",
    "deepgram-sdk>=7.2.0",
    "anthropic>=0.102.0",
    "supabase>=2.30.0",
]

[tool.uv]
dev-dependencies = [
    "ruff>=0.15.0",
    "pytest>=8.0.0",
    "pytest-asyncio>=0.25.0",
    "httpx>=0.28.0",
]
```

**Do NOT use:** `poetry`, `pipenv`, or `requirements.txt` — `uv` supersedes all of
these for speed and correctness. The project constraint is `uv` (see PROJECT.md).

### Web Framework

| Technology | Version | Purpose | Why |
|------------|---------|---------|-----|
| FastAPI | 0.136.1 | HTTP + WebSocket server | ASGI-native; `@app.websocket()` is first-class; Pydantic v2 models built-in |
| Uvicorn | 0.42.0 | ASGI server | Handles HTTP/1.1, HTTP/2, WebSocket in a single process; --workers for prod |

**WebSocket audio streaming pattern (asyncio.Queue):**

```python
from fastapi import FastAPI, WebSocket
import asyncio

app = FastAPI()

@app.websocket("/audio/stream/{session_id}")
async def audio_stream(ws: WebSocket, session_id: str):
    await ws.accept()
    audio_q: asyncio.Queue[bytes] = asyncio.Queue(maxsize=100)

    async def receiver():
        try:
            while True:
                data = await ws.receive_bytes()
                await audio_q.put(data)
        except Exception:
            await audio_q.put(None)  # sentinel

    async def forwarder():
        async with deepgram_live_connection(session_id) as dg:
            while True:
                chunk = await audio_q.get()
                if chunk is None:
                    break
                await dg.send(chunk)

    await asyncio.gather(receiver(), forwarder())
```

Key rules:
- Keep the WebSocket event loop free — offload CPU-bound work to `asyncio.to_thread()`.
- Binary frames only (`receive_bytes()` / `send_bytes()`), never text for audio.
- Bound the queue (`maxsize=100`) to apply backpressure rather than unbounded buffering.
- One Fly.io instance per active audio session is sufficient for v0.1 (5–10 testers);
  no Redis pub/sub needed at that scale.

**Do NOT use:** Synchronous `def` route handlers for WebSocket endpoints — they block
the event loop and will deadlock under concurrent connections.

Confidence: HIGH — FastAPI docs + multiple 2025 streaming guides.

### Deepgram (Real-Time Transcription + Diarization)

| Package | Version | Purpose |
|---------|---------|---------|
| `deepgram-sdk` | 7.2.0 | Streaming transcription with speaker diarization |

v7 (released 2026-04-27) reorganized type names into domain-specific namespaces
(`listen.v1.types`, `agent.v1.types`). v7.2.0 (2026-05-19) fixes boolean WebSocket
query parameter lowercasing — critical for `diarize=true` to reach the API correctly.
Do not pin to v6.x.

Configuration for Rapport:
- Model: `nova-3` (latest generation, best diarization)
- Parameters: `diarize=True`, `smart_format=True`, `language="en"`, `utterances=True`
- Streaming: Listen v1 (general-purpose live transcription)
- Do NOT use: Listen v2 (`conversational AI` mode) — designed for voice agents with
  turn detection, not passive conversation capture.

Speaker diarization on streaming: use `diarize=true`; `diarize_model` param is not
accepted on streaming (only batch). Speaker labels appear as `speaker: 0`, `speaker: 1`
on each word in the response.

Isolation requirement (from PROJECT.md): All `deepgram_sdk` types must stay inside
`transcription.py`. The rest of the backend touches only your own domain types.

Confidence: HIGH — official Deepgram docs + v7 release notes verified.

### Claude API (Summarization, Entity Extraction, Card Generation)

| Package | Version | Purpose |
|---------|---------|---------|
| `anthropic` | 0.102.0 | Claude Sonnet 4.6 (cards) + Haiku 4.5 (classify) |

**Prompt caching setup for high-volume post-meeting summaries:**

The system prompt for card generation is stable across all meetings. Cache it with an
explicit `cache_control` block. Minimum 1,024 tokens for Sonnet 4.6; at that threshold,
cache reads cost 0.1x base input price.

```python
import anthropic

client = anthropic.Anthropic()  # ANTHROPIC_API_KEY from env

CARD_SYSTEM = """
You are a memory assistant. Given a meeting transcript with speaker labels,
produce a JSON memory record with: person_name, summary (2 sentences),
open_loops (list of promises made), human_details (1-2 personal facts).
...
"""  # Must be >= 1024 tokens to cache; pad if needed with examples

async def generate_memory_card(transcript: str) -> dict:
    response = await client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=512,
        system=[
            {
                "type": "text",
                "text": CARD_SYSTEM,
                "cache_control": {"type": "ephemeral"},  # cache the stable system prompt
            }
        ],
        messages=[{"role": "user", "content": transcript}],
    )
    return parse_card(response.content[0].text)
```

For the Haiku 4.5 classifier (intent/entity tagging), minimum is 4,096 tokens — only
cache if the classifier prompt is that long. If not, skip caching for Haiku calls.

TTL: default 5 minutes is fine for post-meeting batch calls (not latency-sensitive).
Use 1-hour TTL (`"ttl": "1h"`) only if the same system prompt is called less frequently
than once per 5 minutes — that is not the Rapport use case.

Monitor `usage.cache_read_input_tokens` in responses; if it stays zero after the first
call, the prompt is below the minimum token threshold and caching is silently not applied.

**Do NOT use:** Automatic top-level `cache_control` for these calls — explicit block-level
control lets you verify exactly where the breakpoint sits and debug cache miss issues.

Confidence: HIGH — verified against official `platform.claude.com/docs/en/build-with-claude/prompt-caching` (2026-05-21).

### Supabase (DB / Auth / Storage — Python backend)

| Package | Version | Purpose |
|---------|---------|---------|
| `supabase` (supabase-py) | 2.30.0 | Auth JWT verification, DB writes, Storage |

For the backend, use `supabase-py` for:
- Verifying user JWTs from iOS app requests (pass the user's access token, call
  `supabase.auth.get_user(token)`)
- Writing memory records to `contacts` and `meetings` tables via the PostgREST client
  (`supabase.table("contacts").upsert(...)`)
- Storing nothing raw — audio goes to Deepgram directly, transcripts are transient per
  PROJECT.md Privacy Charter

**Do NOT use** direct `asyncpg` connections to Supabase's connection pooler (port 6543)
without disabling prepared statement caching. Supabase's PgBouncer in transaction mode
breaks asyncpg's default prepared statement behavior. For v0.1 with 5–10 testers, the
PostgREST client via `supabase-py` has zero connection-pooling complexity and is the
right choice. Direct asyncpg is an optimization for high-traffic scale, not for pilot.

**Do NOT use:** Supabase Realtime on the backend — the backend pushes, it does not
subscribe.

Confidence: HIGH — supabase-py docs + asyncpg pooler issue confirmed in multiple 2025 sources.

---

## Layer 3: Glasses Integration (Meta Wearables Device Access Toolkit)

**Status: DEVELOPER PREVIEW — opened May 2026. All API names provisional.**

| Component | Details |
|-----------|---------|
| SDK path | Native (Device Access Toolkit) — the ONLY path with microphone access |
| Web Apps path | Does NOT have microphone access; excluded per PROJECT.md |
| Current version | v0.7.0 |
| SPM URL | `https://github.com/facebook/meta-wearables-dat-ios` |
| Documentation | `wearables.developer.meta.com/docs` |

### Installation

In Xcode: File → Add Package Dependencies → enter
`https://github.com/facebook/meta-wearables-dat-ios` → select the latest tag.

### What v0.7 Exposes

v0.7 added Display support (new in May 2026). Known available capabilities:
- **Display**: Text, images, lists, buttons, video playback on the Ray-Ban Display
- **Camera**: Video streaming, photo capture, configurable resolution/frame rate
- **Microphone/Audio**: Accessed via iOS/Android Bluetooth profiles (not a direct audio
  API — the toolkit surfaces the glasses as a Bluetooth audio source)
- **Neural Band**: Predefined pinch and swipe gestures only. **No custom gesture
  support.** Pinch = the one input trigger for tagging a conversation session.
- **Sensors**: Motion, orientation, GPS (via phone)

### Isolation Architecture (Non-Negotiable per PROJECT.md)

All Meta Toolkit types are contained in `GlassesService.swift`. Nothing outside that
file imports the Toolkit framework. This allows:
- Mock injection for testing without hardware
- API-name changes (inevitable in preview) to require edits in one file only
- Clear audit surface for what the Toolkit is and is not allowed to do

```swift
// GlassesService.swift — ONLY file that imports the toolkit
import MetaWearablesDAT  // (verify exact import name against current docs)

protocol GlassesServiceProtocol {
    func displayCard(_ card: GlanceCard) async throws
    func startAudioSession() async throws -> AsyncStream<Data>
    func onPinch(_ handler: @escaping () -> Void)
}

final class MetaGlassesService: GlassesServiceProtocol {
    // Toolkit calls here
}

final class MockGlassesService: GlassesServiceProtocol {
    // Mock Device Kit or in-memory stub
}
```

### Mock Device Kit

The Toolkit ships a Mock Device Kit for testing without physical hardware. It supports:
- Pairing a mock device
- Simulating permissions and media streaming
- Changing device state programmatically

For v0.1 development: run 100% of feature development against MockGlassesService. Only
switch to MetaGlassesService for hardware integration testing with real glasses.

### Critical Caveats

1. **API names will change.** This is v0.7 of a May 2026 preview. The reference docs at
   `wearables.developer.meta.com/docs/reference/ios_swift/dat/0.7` are the authoritative
   source; do not trust training data for exact type/method names.
2. **Monocular display, 3-line limit, ~1-second surface.** The display is not a screen.
   Cards must fit 3 lines, then auto-fade. Never port phone UI.
3. **No custom Neural Band gestures.** Pinch is the only reliable trigger.
4. **Supply-constrained hardware.** Physical testing is limited; Mock Device Kit is the
   primary development environment.
5. **100-tester limit.** Developer preview release channels allow up to 100 testers —
   this is the pilot ceiling.

Confidence: MEDIUM — SDK is in preview; display APIs confirmed via GitHub discussion #178
and FAQ. Exact Swift type names require validation against live docs.

---

## Layer 4: Infrastructure

### Database / Auth / Storage

| Service | Purpose | Why |
|---------|---------|-----|
| Supabase (cloud) | Postgres DB, Auth, Storage | Managed; no DB ops; built-in RLS; Auth handles JWT+OAuth |
| Supabase CLI | Local dev | `supabase start` spins up Postgres + Auth + Studio via Docker Compose |

Local dev setup:
```bash
npm install -D supabase   # install as dev dependency (global install not supported via npm)
supabase init             # creates supabase/ config dir
supabase start            # starts local stack at localhost:54321
```

Studio available at `http://localhost:54323` for table editing and SQL.

Row-Level Security (RLS): enable on all user-data tables from day one. User can only
read/write rows where `user_id = auth.uid()`. This is the Privacy Charter's "on-device
first / data minimization" at the DB layer.

### Backend Hosting

**Recommendation: Fly.io (primary) over Render**

| Criterion | Fly.io | Render |
|-----------|--------|--------|
| WebSocket support | First-class, native | Supported but not a core feature |
| Latency | Edge deployment, 35+ regions | AWS-region-bound |
| Cost (1 vCPU / 2 GB) | ~$10.70/month | ~$25+/month |
| Persistent connections | No timeout limits | No timeout limits |
| Config | `fly.toml` | `render.yaml` |

For Rapport, audio WebSocket sessions are the most latency-sensitive operation. Fly.io's
edge placement cuts round-trip time meaningfully for US-coast testers. At 5–10 concurrent
testers the difference is small, but Fly.io also costs less and is where the FastAPI
ecosystem has the most documented WebSocket guidance.

Fly.io fly.toml WebSocket-relevant config:
```toml
[[services]]
  internal_port = 8000
  protocol = "tcp"

  [[services.ports]]
    handlers = ["tls", "http"]
    port = 443
    tls_options = { alpn = ["h2", "http/1.1"] }
```

Fly handles TLS termination — use `wss://` URLs on iOS; no self-signed cert management.

For v0.1 (5–10 testers): a single `shared-cpu-1x` machine (1 vCPU, 256 MB) is
sufficient. Scale to `shared-cpu-2x` if audio latency degrades.

**Do NOT use:** Serverless platforms (Vercel, AWS Lambda, Google Cloud Run in serverless
mode) — they terminate idle connections and cannot hold a WebSocket open for the
duration of a meeting.

Confidence: MEDIUM-HIGH — Fly.io WebSocket docs + 2025/2026 cost comparisons verified.

---

## Layer 5: Dev Tooling

### Python

| Tool | Version | Purpose | Why |
|------|---------|---------|-----|
| `ruff` | 0.15.x | Linting + formatting | Replaces flake8 + black + isort in one tool; 100x faster; pyproject.toml config |
| `pytest` | 8.x | Test runner | Standard; FastAPI docs use it |
| `pytest-asyncio` | 0.25.x | Async test support | Required for `async def` test functions on WebSocket endpoints |
| `httpx` | 0.28.x | HTTP test client | Used with FastAPI's `TestClient`; supports async |

ruff pyproject.toml config:
```toml
[tool.ruff]
target-version = "py312"
line-length = 88

[tool.ruff.lint]
select = ["E", "F", "I", "UP", "B"]  # pycodestyle, pyflakes, isort, pyupgrade, bugbear
```

WebSocket testing pattern for FastAPI:
```python
from fastapi.testclient import TestClient

def test_audio_websocket_accepts_binary():
    with TestClient(app).websocket_connect("/audio/stream/test-session") as ws:
        ws.send_bytes(b"\x00" * 1024)  # 1KB dummy audio frame
        # assert no disconnect, no error response
```

Use `TestClient` (synchronous wrapper) for WebSocket tests — `httpx.AsyncClient` does
not support WebSocket connections.

### iOS / Swift

| Tool | Version | Purpose | Why |
|------|---------|---------|-----|
| `swift-format` | Ships with Xcode 16+ | Formatting | First-party, in toolchain, no extra install |
| `SwiftLint` | latest | Style + logic linting | Catches force-casts, unused vars, dangerous patterns that `swift-format` ignores |

Use both: `swift-format` auto-fixes style; SwiftLint catches logic-level issues and
blocks commits on violations. Run both in CI.

Swift 6 language mode: add `--language-mode 6` to SwiftFormat configuration.

**Do NOT use:** Mint (Swift tool version manager) unless CI requires pinned versions.
For a small team, Xcode-bundled `swift-format` + a pinned SwiftLint version in a
`.swiftlint.yml` is sufficient.

### CI/CD

Monorepo (ios/ + backend/ + infra/) — run separate CI jobs per path:

- `backend/**` → `uv sync && ruff check . && pytest`
- `ios/**` → `xcodebuild test`
- `infra/**` → `supabase db push` (migration validation)

GitHub Actions is the default CI for a project at this scale. No recommendation for
a specific paid CI service.

---

## Alternatives Considered

| Category | Recommended | Alternative | Why Not |
|----------|-------------|-------------|---------|
| iOS WebSocket | URLSessionWebSocketTask | Starscream | Starscream solved pre-iOS 15 bugs; those are fixed; adds dependency for no gain |
| iOS state | @Observable macro | Combine / TCA | TCA is complex for a 3-screen app; Combine is the old pattern superseded by Observable |
| Backend hosting | Fly.io | Render | Render costs more, less native WebSocket story, AWS-region-bound latency |
| Python DB access | supabase-py (PostgREST) | asyncpg direct | asyncpg + Supabase pooler requires NullPool + disabled statement cache; not worth the complexity at pilot scale |
| Python linting | ruff | flake8 + black | ruff replaces both; faster; single config block |
| Claude caching | Explicit `cache_control` blocks | Automatic top-level | Automatic mode is a black box; explicit breakpoints are debuggable and auditable |

---

## Installation Commands

### Backend (Python)

```bash
# Initialize project
uv init rapport-backend
cd rapport-backend

# Add production dependencies
uv add "fastapi[standard]>=0.136.0" "uvicorn[standard]>=0.42.0" \
       "deepgram-sdk>=7.2.0" "anthropic>=0.102.0" "supabase>=2.30.0"

# Add dev dependencies
uv add --dev "ruff>=0.15.0" "pytest>=8.0.0" "pytest-asyncio>=0.25.0" "httpx>=0.28.0"

# Run dev server
uv run uvicorn app.main:app --reload --port 8000
```

### iOS

Add packages via Xcode (File → Add Package Dependencies):
- `https://github.com/supabase/supabase-swift` → 2.46.0
- `https://github.com/google/GoogleSignIn-iOS` → 9.1.0
- `https://github.com/facebook/meta-wearables-dat-ios` → latest tag (currently 0.7.x)

### Infrastructure

```bash
# Supabase local dev
npm install -D supabase
npx supabase init
npx supabase start

# Fly.io
fly launch --name rapport-backend --region iad  # US East for initial pilot
fly deploy
```

---

## Sources

- Deepgram Python SDK v7.2.0 release: https://github.com/deepgram/deepgram-python-sdk/releases
- Deepgram diarization docs: https://developers.deepgram.com/docs/diarization
- Anthropic prompt caching docs: https://platform.claude.com/docs/en/build-with-claude/prompt-caching
- Anthropic Python SDK releases: https://github.com/anthropics/anthropic-sdk-python/releases
- supabase-swift releases: https://github.com/supabase/supabase-swift/releases
- supabase-py PyPI: https://pypi.org/project/supabase/
- GoogleSignIn-iOS releases: https://github.com/google/GoogleSignIn-iOS/releases
- Meta Toolkit announcement: https://developers.meta.com/blog/introducing-meta-wearables-device-access-toolkit/
- Meta Toolkit iOS GitHub: https://github.com/facebook/meta-wearables-dat-ios
- Meta Toolkit v0.7 display announcement: https://github.com/facebook/meta-wearables-dat-ios/discussions/178
- Meta Wearables FAQ: https://developers.meta.com/wearables/faq/
- FastAPI WebSocket docs: https://fastapi.tiangolo.com/advanced/websockets/
- uv + FastAPI integration: https://docs.astral.sh/uv/guides/integration/fastapi/
- Fly.io WebSockets: https://fly.io/blog/websockets-and-fly/
- Render WebSocket docs: https://render.com/docs/websocket
- Fly.io vs Render comparison: https://northflank.com/blog/flyio-vs-render
- @Observable migration guide: https://developer.apple.com/documentation/SwiftUI/Migrating-from-the-observable-object-protocol-to-the-observable-macro
- URLSession vs Starscream: https://getstream.io/blog/swift-websockets-starscream-urlsession/
- ruff docs: https://docs.astral.sh/ruff/configuration/
- Supabase local development: https://supabase.com/docs/guides/local-development
