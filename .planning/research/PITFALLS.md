# Domain Pitfalls: Rapport (Smart Glasses Conversation-Memory App)

**Domain:** Wearable AI assistant / ambient computing / personal CRM
**Researched:** 2026-05-21
**Confidence:** HIGH for technical pitfalls (verified against official docs), MEDIUM for product/UX (synthesized from analogous products), HIGH for privacy/trust (verified against real incidents)

---

## Critical Pitfalls

Mistakes that cause rewrites, user trust loss, or project shutdown.

---

### C1: Audio WebSocket Chunk Ordering and Reconnection

**What goes wrong:**
Audio arrives at the FastAPI backend in binary frames. Under network stress — particularly on mobile LTE or WiFi hand-off — frames arrive out of order, duplicate, or with gaps. Without explicit sequence tracking the Deepgram session receives garbled interleaved audio from two conversations or a conversation and silence, producing nonsense transcripts that Claude then extracts hallucinated facts from.

The second failure is reconnection thundering herd: if 10 pilot users lose connectivity simultaneously (conference wifi blip), all clients retry at the same interval and hammer the backend at once.

**Why it happens:**
TCP guarantees order within a single connection but a reconnect creates a new stream with no sequence context. The iOS `AVAudioSession` interruption handler fires mid-frame. The FastAPI WebSocket handler, if written naively with `if len(buffer) >= size` instead of a `while` loop, silently drops frames.

**Consequences:**
- Transcript fragments from two separate conversations get merged
- Claude hallucinates facts that were never said
- Trust destruction: tester sees a card about the wrong person's open loop

**Prevention:**
- Attach monotonic sequence numbers to every audio chunk before sending
- Server-side: drop or log-warn any chunk with sequence gap > 3; do not pass to Deepgram
- Client reconnection: exponential backoff with jitter, cap at 30 seconds
- Use binary WebSocket frames (not text/base64); ~70% smaller, less framing overhead
- Buffer processing loop: `while len(buf) >= CHUNK_SIZE:` not `if`

**Warning signs:**
- Transcripts containing non-sequiturs mid-sentence
- Deepgram NET-0001 errors (client timeout — no audio for 10 seconds) in logs
- iOS syslog showing `AVAudioSessionErrorCodeCannotStart` after backgrounding

**Phase to address:** Audio pipeline phase (before any memory extraction is built)

---

### C2: Deepgram Streaming Session Management

**What goes wrong:**
Three distinct failure modes:

1. **Token TTL mismatch.** Temporary JWTs have a 30-second default TTL and a maximum of 3600 seconds. If the iOS app caches a token and tries to open a new WebSocket session 35 minutes later (user puts phone down between meetings), the connection fails with 401 Unauthorized. The app shows no error, the recording session silently does nothing, and the user loses a full meeting.

2. **KeepAlive neglect.** Deepgram closes connections with NET-0001 after 10 seconds of no audio. During a pause in conversation the iOS mic may send silence below Deepgram's VAD threshold, or the app may pause sending entirely. The connection drops, no reconnect logic fires, and the rest of the meeting is unrecorded.

3. **Diarization billing surprise.** Speaker diarization on streaming is billed as an add-on at $0.0020/min on top of base transcription cost. A 100-person pilot where each user has 3 one-hour meetings per week is 300 hours/week. At current rates (Nova-3 ~$0.0046/min + $0.0020/min diarization = ~$0.0066/min) that is roughly $119/week in transcription alone — a number that looks fine in a spreadsheet but surprises teams who only modeled base rates. Multichannel audio doubles the cost.

**Why it happens:**
The temporary token TTL issue is under-documented. Most tutorials show hardcoded API key auth. Teams only discover the TTL problem when users report "it stopped working randomly."

**Consequences:**
- Silent data loss (meetings not recorded, no user-visible error)
- Billing shock at pilot scale that was not modeled

**Prevention:**
- Generate a fresh temporary token server-side at the start of each recording session, not on app boot; set TTL to 3600 seconds as a safe maximum
- Send KeepAlive messages every 8 seconds when audio is paused (below a silence threshold)
- Send explicit CloseStream when a session ends — do not just drop the TCP connection
- Model Deepgram cost at p95 meeting length (not average) before pilot launch
- Set a Deepgram spend alert at 2x expected monthly cost

**Warning signs:**
- HTTP 401 from Deepgram WebSocket handshake in backend logs
- NET-0001 errors clustering around meeting pause points
- Monthly Deepgram invoice 50-80% higher than model predicted

**Phase to address:** Transcription service phase; billing model must be built before pilot recruitment

---

### C3: Claude API Latency — Glance Card vs. Post-Meeting Extraction

**What goes wrong:**
Teams treat all Claude calls as equivalent and send every extraction through the same synchronous path. The glance card (calendar-triggered, shown 5 minutes before a meeting) has a hard 1-2 second user perception window. Post-meeting extraction (summarise 45 minutes of transcript) is legitimately async and can take 15-30 seconds with a long context window.

If the glance card generation shares infrastructure priority with post-meeting analysis, a heavy batch job delays the pre-meeting card. The tester walks into the meeting, glances up, sees nothing, and concludes the product doesn't work.

A secondary failure: Claude Sonnet 4.6 p95 TTFT is measurably slower than Haiku 4.5 (Haiku p95 on long prompts is ~843ms vs. Sonnet which runs ~2-4x slower at high load). For a 3-line glance card that requires no reasoning depth, using Sonnet is wasted latency and cost.

**Why it happens:**
The architecture is designed for correctness first. Latency is treated as an afterthought until testers complain.

**Consequences:**
- Core product moment (glance before meeting) fails its timing contract
- Tester perception: "the product is slow" — hard to recover from in a 100-person pilot

**Prevention:**
- Route glance card generation through Haiku 4.5; post-meeting extraction through Sonnet 4.6
- Glance card generation is always from stored memory records (already computed), not live inference — this is the intended design. Never compute a glance card synchronously from a raw transcript
- Post-meeting extraction must be queued and run asynchronously; never block a user-facing response on it
- Set a 2-second hard timeout on the Haiku call for card retrieval; surface a degraded "no card" state rather than blocking

**Warning signs:**
- Glance card p95 latency > 2 seconds in staging
- Post-meeting job queue depth growing between meetings
- Sonnet API timeout errors (429 or 529) during business hours

**Phase to address:** Card rendering phase and memory extraction phase (must design the async split before implementing either)

---

### C4: Prompt Engineering Failure — Hallucinated Open Loops and Human Facts

**What goes wrong:**
The extraction prompt asks Claude to find "open loops (promises made)" and "1-2 human details" from a transcript. Without grounding constraints, Claude will:

1. **Invent open loops** when none were explicitly made ("you mentioned you'd think about it" is fabricated from hedging language)
2. **Over-extract human facts** — turn a passing mention into a permanent character trait ("they mentioned their daughter's soccer game" becomes a "human detail" shown every time you meet them forever)
3. **Attribute to the wrong speaker** — when diarization is imperfect, SPEAKER_0 and SPEAKER_1 labels are unreliable, and Claude may attribute a promise made by the other person to the user
4. **Hallucinate recall** — if the transcript is short or garbled, Claude fills gaps with plausible-sounding content

The glance card showing "You promised to intro them to Sarah" when no such promise was made is a trust-destroying moment.

**Why it happens:**
Open-ended extraction prompts with no null-case handling. "Give me an out" instruction missing (Claude wants to be helpful and will manufacture output rather than return empty).

**Consequences:**
- Tester acts on a fabricated commitment
- Tester shows a contact a wrong "human detail" in conversation
- Complete loss of trust in the product

**Prevention:**
- Structure the prompt as evidence-first: "Quote the exact words from the transcript that support each open loop. If no exact quote exists, return null for that field."
- Explicitly instruct: "It is correct and preferred to return null if no clear open loop was stated. Do not infer or paraphrase into an open loop."
- Include speaker label in all extracted items: `{ "loop": "...", "attributed_to": "SPEAKER_1", "verbatim_quote": "..." }`
- Post-extraction validation step: if `verbatim_quote` not found in transcript, reject the item
- For diarization confidence: surface a low-confidence flag on any fact extracted when diarization word error rate is above threshold
- Run extraction twice with temperature 0; if outputs disagree on a fact, mark it as LOW confidence and do not show on glance card

**Warning signs:**
- Extracted open loops lack a verbatim quote field
- Extraction output rate is 100% (no null returns) — this means Claude is always generating content, which is statistically unlikely for real conversations
- Testers report "that's not what I said"

**Phase to address:** Memory extraction phase — must be addressed before any real transcripts are processed

---

### C5: iOS Background Audio Capture Restrictions

**What goes wrong:**
The iOS app must capture audio continuously from the glasses mic while the phone is locked or backgrounded (the user is having a meeting, phone in pocket). Without the correct entitlements and `AVAudioSession` configuration, iOS silently suspends the audio capture when the app moves to background, the screen locks, or a phone call arrives. The user does not know recording stopped. The transcript is incomplete.

Secondary failure: the watchdog process terminates background audio apps that hold a recording session too long without sending data to the system, treating them as misbehaving. This manifests as recording sessions ending after variable intervals (15-40 minutes) for a subset of users.

**Why it happens:**
- App missing `UIBackgroundModes: audio` in `Info.plist`
- `AVAudioSession` category set to `.record` but not activated with the `.allowBluetooth` option required for external mic sources from glasses
- No audio interruption handler to restart session after phone call ends
- Testing only in foreground during development

**Consequences:**
- Meeting transcripts that are cut in the middle
- Background terminations appear only on real user devices, not in simulator or lab testing

**Prevention:**
- Declare `UIBackgroundModes: audio` in `Info.plist` before any audio testing
- Activate `AVAudioSession` with `.record` category and `.allowBluetooth` + `.defaultToSpeaker` options
- Register for `AVAudioSession.interruptionNotification` and implement restart logic
- Register for `AVAudioSession.routeChangeNotification` to handle glasses mic disconnect/reconnect
- Test specifically: lock screen during active recording session; receive a phone call during recording; receive a FaceTime during recording
- Do not rely on simulator — background audio behavior is device-only

**Warning signs:**
- Recording sessions that consistently end at ~15 minute marks for some users
- `AVAudioSessionErrorCodeCannotStart` appearing in device logs (not simulator)
- Transcript coverage below 80% of meeting duration in production

**Phase to address:** iOS audio pipeline phase — first thing to validate on real hardware

---

### C6: Meta Toolkit API Instability

**What goes wrong:**
The Meta Wearables Device Access Toolkit entered public developer preview in December 2025. The toolkit is explicitly a preview — Meta has stated they will introduce new features and improvements to APIs in 2026 with no concrete timelines. All API names are subject to change before general availability.

If Meta Toolkit types and method calls are scattered throughout the iOS codebase, a single breaking SDK update requires finding and changing dozens of call sites under time pressure, risking regressions.

The secondary failure is the Mock Device Kit diverging from real hardware behavior. Teams build against the mock, ship to testers, and discover that the real Display renders text at different line lengths, the Neural Band pinch event fires with different timing characteristics, or the audio routing from real glasses differs from the mock.

**Why it happens:**
- Natural tendency to call SDK methods directly where needed rather than behind a protocol
- Under-investment in hardware testing early (supply-constrained device availability)

**Consequences:**
- SDK update forces multi-day fire drill to find all call sites
- Glance card text truncated on real hardware that looked fine in mock
- Neural Band pinch events missed in production but not in testing

**Prevention:**
- All Meta Toolkit calls must live exclusively in `GlassesService.swift` — this is already in PROJECT.md as a hard constraint. Enforce it via a `grep` lint step in CI that fails if Meta Toolkit types appear outside `ios/Services/GlassesService.swift`
- `GlassesService` exposes only Rapport's own types (never leaks `MetaDisplayCard`, `NeuralBandEvent` etc.)
- Maintain a `MockGlassesService` that conforms to the same protocol for unit testing
- When real hardware becomes available, run the full card render suite on device before any tester ships
- Subscribe to `developers.meta.com/wearables` changelog; make SDK updates a sprint-blocking issue

**Warning signs:**
- Import of Meta Toolkit types appearing in files other than `GlassesService.swift`
- Glance card character count that works in mock fails on real Display
- Any Meta developer forum post about "breaking changes in upcoming release"

**Phase to address:** Establish the `GlassesService` protocol boundary in Phase 1 before any feature work. Never defer this.

---

### C7: Supabase Connection Exhaustion Under WebSocket Load

**What goes wrong:**
The FastAPI backend maintains long-lived WebSocket connections with iOS clients while simultaneously writing transcription chunks and memory records to Supabase. Each WebSocket handler that does a database write opens a short-lived connection to Supabase via `asyncpg` or SQLAlchemy async. Under pilot load (50 concurrent active sessions), the pool exhausts Supabase's connection limit for the free/starter tier (approximately 30 direct connections on the free plan, 60 on Pro with Supavisor transaction mode).

When the pool exhausts, `db.execute()` calls hang, back-pressure propagates to the WebSocket handler, and audio chunks start queuing in memory. The Python process runs out of memory and crashes. All active sessions disconnect simultaneously.

**Why it happens:**
- FastAPI async handlers spawn database writes per-chunk rather than batching
- asyncpg connection pool configured with default settings that don't match Supabase's tier limits
- Supavisor transaction-mode pooling not configured (direct connections used instead)

**Consequences:**
- Cascading crash of all active sessions during a high-usage window
- Partial transcripts for all users mid-meeting

**Prevention:**
- Always connect to Supabase via Supavisor's transaction mode pooler URL (port 6543), not the direct connection (port 5432)
- Configure the asyncpg pool `max_size` to stay below 80% of Supavisor's configured pool limit for the tier
- Do not write audio chunks to the database — write only final transcript utterances, and batch those (buffer 30 seconds of utterances, write once)
- Use Supabase Storage (not the database) for any blob data
- Load-test at 2x expected pilot concurrency before recruiting testers

**Warning signs:**
- `asyncpg.TooManyConnectionsError` in backend logs
- Supabase dashboard showing connection count approaching tier limit
- Backend memory usage trending upward between restarts (chunk buffering leak)

**Phase to address:** Backend infrastructure phase — configure Supavisor before writing any database code

---

## Product and UX Pitfalls

---

### P1: Glance Card Information Overload

**What goes wrong:**
The Meta Ray-Ban Display is a monocular HUD with approximately 1 second of user attention before the eye returns to the environment. The product spec says 3 lines, auto-fade. The failure mode is treating this as "3 lines of text" and packing each line with data: "Alex Chen | Sequoia | Series A lead | Wants intro to YC W24 companies | Dog named Mango | Promised to send deck."

The user's working memory cannot parse 6 data points at 1-second glance velocity. They read nothing useful. The card becomes noise. After three bad experiences they stop glancing.

A subtler failure: showing a card that is factually correct but contextually wrong — the card for "Alex Chen" appears when you're talking to a different Alex (two attendees share a first name). The user says something personal thinking it's the right person. This is the wearable equivalent of calling someone by the wrong name — far worse than showing nothing.

**Why it happens:**
- Engineers and PMs see a glance card as a miniature dashboard
- No constraint on card content at generation time — Claude will fill all 3 lines with the richest data it has
- Identity resolution relies solely on calendar attendee matching without cross-checking

**Consequences:**
- Card becomes visual noise; testers stop using it
- Wrong-person card destroys trust with a contact, not just with the product

**Prevention:**
- Hard-code the structure: Line 1 = name only. Line 2 = one open loop (max 8 words). Line 3 = one human fact (max 8 words). Reject anything longer in the card renderer.
- Do not show a card unless identity confidence is HIGH (calendar match + spoken name match, or operator-confirmed in v0.1)
- In v0.1 with operator mode, the human operator is the identity resolution layer — lean into this
- User-test card content at intended display size and duration (1 second) before pilot; most cards that seem readable on a phone screen are unreadable at glance speed

**Warning signs:**
- Card content in staging longer than 80 characters total
- Testers reporting "I couldn't read it in time"
- Any card showing for a meeting with ambiguous attendee names

**Phase to address:** Card rendering phase and card content spec — establish character limits before any card is generated

---

### P2: Onboarding Friction Killing the Pilot Before It Starts

**What goes wrong:**
The Rapport onboarding stack is: (1) iOS app install, (2) Google Calendar OAuth, (3) Meta hardware pairing via Meta AI app, (4) Rapport app pairing with glasses, (5) first recording session, (6) trust explanation (what gets stored, how to wipe it). Each step has drop-off risk. On supply-constrained hardware with a developer preview SDK where the pairing flow "may feel clunky" (confirmed by Meta developer community), the compound drop-off can exceed 60% before the first card is ever seen.

Industry data: up to 75% of users abandon a product in the first week if onboarding fails to deliver value early. For hardware products with multi-step pairing, this is worse.

**Why it happens:**
- The engineering team owns setup; no one owns the first-use journey end to end
- OAuth error states are not handled gracefully ("unknown error, try again")
- Testers don't have a human to call when stuck

**Consequences:**
- A 100-person pilot where 60 never get to the first card is not a pilot — it's a support nightmare
- Negative word-of-mouth from frustrated early testers poisons later cohorts

**Prevention:**
- In v0.1, treat every tester as a concierge onboarding: async 1:1 setup call or chat support
- Measure funnel drop-off at each step from day one; instrument all OAuth redirect outcomes
- Build a minimal "setup checklist" screen in the iOS app that shows green/red state for each dependency (Calendar connected, Glasses paired, first test card pushed)
- Test the full onboarding flow on someone who did not build it before recruiting external testers
- Provide a manual override: if Calendar OAuth fails, let the operator push a test card anyway to demonstrate value

**Warning signs:**
- Any tester who completes Calendar OAuth but does not complete glasses pairing within 48 hours
- Support messages containing "I tried to connect" — this is a failure state, not a question
- Onboarding completion rate below 70% for invited testers

**Phase to address:** Pilot preparation phase — build the full onboarding flow as a first-class deliverable, not an afterthought

---

### P3: Privacy Perception — The "Am I Being Tracked?" Moment

**What goes wrong:**
A Rapport user has a meeting with a contact. After the meeting, the user's glasses produce a memory record: the contact's name, what was discussed, and a personal detail. Later, that contact learns (from the user, from a demo, from gossip) that their conversation was recorded and summarised by an AI.

The contact's reaction is not neutral. Even if the recording was legal (one-party consent in many US states), the social contract of a conversation carries an implicit assumption of privacy. The contact did not consent to being profiled. They feel surveilled. The relationship is damaged. The contact tells others. The product gains a "creepy" reputation — the same reputational wound that killed early Google Glass consumer adoption and contributed to Humane AI Pin's failure.

The subtler version: the Rapport user themselves feels violated when they realise their own casual mentions ("I should call my sister") are being stored as memory records. They did not intend those moments to be captured.

**Why it happens:**
- Privacy Charter is written and understood by the team but not communicated to contacts
- Consent in ambient recording products defaults to "the user consented" — but the people around the user did not
- Memory records feel innocuous during setup demos but feel surveillance-like when discovered after the fact

**Consequences:**
- Reputational damage that cannot be undone with a product update
- Potential legal exposure in two-party consent states (California, Florida, etc.) if contacts are not informed
- Loss of pilot testers who feel their relationships are being damaged

**Prevention:**
- Build a "conversation disclosure" feature: a phrase or gesture the user can use to tell a contact "this conversation may be summarised by my assistant"
- The Privacy Charter must be user-facing, not just internal — ship a plain-English "what Rapport stores" summary that testers can share with contacts
- Default memory scope to the user's own commitments and the contact's volunteered details; do not extract the contact's private information (what they're working on, their family, their concerns)
- Legal review: confirm one-party consent coverage in all pilot tester locations before recording any real conversations
- Operator mode in v0.1 actually helps here: human operator composing the card is a natural brake on over-extraction

**Warning signs:**
- Any tester asking "can I show this to [contact]?" — this means the tester is uncertain whether showing the record is appropriate
- Any contact of a tester asking "is [tester] recording our calls?"
- Testers requesting data wipes for specific people after a conversation

**Phase to address:** Before any real conversations are captured — Privacy Charter communication must be a deliverable in the pilot prep phase, not after testers are recruited

---

## Privacy and Trust Pitfalls

---

### T1: PII Leaking Through Logs

**What goes wrong:**
The backend logs contain PII that was never intended to be there. Common sources:

1. An exception handler logs the full exception context, which includes the transcript text that was being processed when the error occurred
2. A debug log line added during development (`logger.debug(f"Processing transcript: {text}")`) is never removed before production
3. A third-party library (Deepgram SDK, SQLAlchemy) logs query parameters, which include name fields from memory records
4. Structured logging serialises the entire request object, which includes the WebSocket message payload (audio chunk metadata with session IDs that map to identities)
5. Error reporting services (Sentry, Datadog) capture local variables on exception, which include transcript fragments

The PROJECT.md constraint is clear: "Never log transcript text, audio, names, or card contents — IDs and event types only." This constraint is violated by exactly the mechanisms above — all of which are automatic, not deliberate.

**Why it happens:**
- Frameworks log more than developers expect by default
- Exception context capture is a feature, not a bug, in most error reporting tools
- Development debug logs survive production deploys

**Consequences:**
- Transcript content sitting in CloudWatch / Datadog / Fly.io logs, accessible to any team member with log access
- A privacy audit or data subject request reveals that the "no transcript storage" promise was technically false
- In a breach scenario, logs are often the attack vector — PII in logs becomes PII in the breach

**Prevention:**
- Implement a `SanitisedLogger` wrapper that scrubs any value matching known PII patterns before writing to any log sink
- Configure the Deepgram SDK and SQLAlchemy to use the minimum log level in production (WARNING, not DEBUG)
- In Sentry/error reporting: explicitly scrub `locals()` capture; use `before_send` hooks to strip transcript-shaped strings
- Add a lint rule / pre-commit hook that rejects any `logger.debug` or `print()` call that references `transcript`, `text`, `name`, or `content` variables
- Quarterly: run a log scrape of the past 30 days looking for strings > 50 characters in a log line (likely to be transcript fragments)

**Warning signs:**
- Any log line longer than 200 characters in the backend logs (transcript fragments are long)
- Exception logs in Sentry showing stack frames with `transcript` or `text` variables in locals
- `DEBUG` level logging active in any production service

**Phase to address:** Backend phase 1 — establish the logging policy and `SanitisedLogger` before any transcript processing is written. Do not defer.

---

### T2: Consent Flows Clicked Through Without Understanding

**What goes wrong:**
The app presents a privacy consent flow: "Rapport records and summarises your conversations. Raw audio is deleted after transcription. You can wipe your data at any time." The user taps "I Agree" in 2 seconds to get to the product. Three months later, a tester is surprised to learn their meeting summaries include what the other person said.

This is the Rewind AI / Limitless Pendant failure mode at small scale. Limitless built "Consent Mode" specifically because users discovered their counterparts were being recorded without knowing. A signed consent form that the user did not read does not protect against the trust damage when the consequences become real.

**Why it happens:**
- Consent flows are legal compliance artifacts designed by lawyers, not trust moments designed by product
- Users pattern-match to GDPR cookie banners and skip without reading
- The implications of ambient recording are non-obvious until they are lived

**Consequences:**
- Users act surprised and feel misled even when legally they consented
- Pilot testers who feel deceived become the loudest negative voices

**Prevention:**
- Replace checkbox consent with a 3-screen walkthrough: (1) What gets recorded, (2) What gets stored and for how long, (3) How to wipe it now and later — requiring a tap per screen, not a single checkbox
- Include a worked example: "After your meeting with [example name], Rapport stores: their name, 1 open loop you made, 1 detail they shared. Here is what that looks like."
- Show the wipe flow during onboarding so users viscerally understand they have control
- For contacts: build a disclosure script ("I use an AI assistant that summarises my meetings — is that OK with you?") and surface it proactively in the app

**Warning signs:**
- Any tester who completes onboarding in under 3 minutes (they clicked through everything)
- Testers who cannot accurately describe what Rapport stores when asked informally
- Any tester who is surprised by what appears in their memory records

**Phase to address:** Onboarding phase — consent flow is a first-class product deliverable

---

### T3: Features That Feel Helpful but Destroy Trust

**What goes wrong:**
Several feature ideas that seem obviously good turn out to be trust-destroying in practice:

**Continuous ambient mode:** Recording all conversations throughout the day, not just tagged ones. Rewind AI's original Mac product did this (screen + audio). Users found it genuinely useful — until they realised it captured conversations they did not intend to save (arguments, medical calls, private moments). The psychological cost of knowing everything is recorded changes behaviour.

**Automatic identity inference from voice:** Matching a new contact's voice to a previous conversation to auto-identify them without a calendar match. This crosses from "memory assistant" to "surveillance device" in user perception, even if the underlying technology is identical to diarization.

**Sharing memory records with contacts:** "Send your memory of this person to a colleague who's about to meet them." Turns a personal memory tool into a distributed dossier system. The contact never consented to being shared.

**Retrospective analysis of historical recordings:** "Here's a pattern we noticed across your last 20 conversations with this person." Even if this is technically possible and accurate, it feels like the product has been watching and judging over time.

**Why it happens:**
The team is building features for power users (founders, VCs) who find more data more valuable. The features are technically feasible and seem to deliver value. The trust cost is invisible until users encounter the feature in a real emotional context.

**Consequences:**
- Product pivots from "helpful memory assistant" to "creepy surveillance tool" in user perception
- Cannot be undone with a product update — trust is not a technical problem

**Prevention:**
- Apply the "newspaper test": would a story headlined "[Product] does [feature]" read as helpful or as a privacy invasion?
- Rapport's Privacy Charter already prohibits facial recognition and biometric identity — extend this to voice-print based identity matching explicitly
- Never build retrospective aggregate analysis features without explicit per-analysis user consent
- Sharing is opt-in, not opt-out, and only of your own commitments (not the contact's details)
- When in doubt, default to the minimum: capture only what was explicitly triggered (pinch), store only commitments and volunteered details, surface only what's immediately useful

**Warning signs:**
- Any feature proposal framed as "the system could automatically..."
- Feature ideas that require storing more than the current session to implement
- Feature ideas that involve processing data about people who did not use the app

**Phase to address:** Product design phase — apply the newspaper test before any feature enters the backlog

---

## Operational Pitfalls

---

### O1: Pilot Failure Modes vs. Launch Failure Modes

**What goes wrong:**
The 5-10 person pilot and the 100-person pilot surface completely different failure classes, and both differ from a launch. Teams assume that "it worked in the pilot" means "it will work at scale."

**Pilot (5-10 testers):**
- Testers are motivated early adopters who will work around problems
- The operator composing cards manually can fix bad AI output before testers see it
- Everyone knows each other; identity ambiguity is zero
- All testers are in similar situations (same hardware, similar meeting patterns)
- Failures are fixed in Slack DMs with the founder

**100-person pilot:**
- Includes less motivated users; silent drop-off without feedback
- Operator mode does not scale — one human cannot compose cards for 100 users having concurrent meetings
- Identity ambiguity appears: common names, multi-person meetings
- Hardware variability: different iOS versions, different connectivity environments
- A single backend crash affects all users simultaneously

**What teams miss:** The 100-person pilot requires automated card generation to be reliable because operator mode is no longer viable. But the automated pipeline is the part that hallucinates, has billing surprises, and has WebSocket reliability issues. The pilot is actually where most of the hard technical problems first manifest at consequence scale.

**Prevention:**
- Define explicit graduation criteria from 5-10 pilot to 100-person pilot: (1) automated pipeline produces cards that operator would approve > 90% of the time, (2) WebSocket session reliability > 95%, (3) no PII in logs audit passing, (4) onboarding completion > 70%
- Do not recruit 100 testers until graduation criteria are met
- Build monitoring dashboards before 100-person pilot, not after first incident
- Have a circuit breaker: if automated card quality degrades, fall back to operator mode for affected users automatically

**Warning signs:**
- Team planning 100-person pilot while still manually reviewing all card output
- No automated quality metric for card extraction
- Onboarding funnel not instrumented before recruiting

**Phase to address:** Between 5-10 pilot and 100-person pilot — graduation criteria must be defined in advance

---

### O2: Operator Mode Does Not Scale Beyond ~10 Users

**What goes wrong:**
Operator mode (human composes and pushes cards to tester glasses) is the right call for v0.1. It eliminates the AI quality problem and validates that card value exists before investing in automation. The pitfall is treating operator mode as a growth strategy.

One human operator can monitor approximately 3-5 concurrent meeting sessions in real time and compose thoughtful cards. At 10 active testers in a single time zone, operator mode becomes reactive triage. At 20+ concurrent sessions, the operator cannot keep up, cards arrive late (post-meeting instead of pre-meeting), and quality degrades because the operator is rushing.

The failure mode: the team extends operator mode past its natural scale limit because automated extraction is not ready. Testers in the 20-50 range get a degraded experience, conclude the product is unreliable, and churn. The team attributes churn to "product-market fit" rather than "we shipped operator mode to the wrong cohort size."

**Prevention:**
- Define operator mode as a validation tool with a hard scale limit of 10 concurrent active users
- Treat the automated pipeline as the true v1.0 product; operator mode is the prototype that validates the card concept
- Do not recruit the second pilot cohort (>10 users) until automated extraction is working
- Build tooling that measures operator response latency (time from session start to card push) so degradation is visible before testers feel it

**Warning signs:**
- Operator composing cards for > 5 active sessions simultaneously
- Card push latency > 10 minutes from session start
- Operator reporting burnout or inability to keep up

**Phase to address:** Pilot design phase — document operator mode's scope and scale limit explicitly before recruiting

---

### O3: Deepgram, Supabase, and Fly.io Cost Surprises at Scale

**What goes wrong:**
Each service has a non-obvious cost driver at pilot scale:

**Deepgram:**
- Base streaming rate (Nova-3): ~$0.0046/min
- Speaker diarization add-on on streaming: $0.0020/min
- 100 users × 3 meetings/week × 45 min average = 13,500 minutes/week = $89.10 base + $27 diarization = ~$116/week = ~$500/month
- If any users stream ambient audio (not just meetings), costs multiply rapidly
- Billing is per-second with no rounding, but abandoned/reconnected sessions that do not send CloseStream are billed for the full connection duration

**Supabase:**
- Free plan: 500MB database, 5GB bandwidth, 50k auth users — fine for pilot
- Pro plan: $25/month — likely required once storage or bandwidth is exceeded
- Database egress is charged at Pro; read-heavy workloads (card lookups) can surprise
- Realtime WebSocket connections have per-project limits that require a support ticket to increase

**Fly.io:**
- Persistent volumes billed on provisioned size even when the machine is stopped
- IPv4 addresses: $2/month each
- Outbound bandwidth: $0.02/GB — a 100-user pilot with audio data passing through can easily generate 50-100GB/month of egress
- WebSocket applications do not trigger Fly.io's autoscaling by default — must configure manually
- Abandoned machines from previous deploys continue billing; teams regularly discover leftover resources

**Prevention:**
- Build a cost model spreadsheet before recruiting any tester. Model at p95 (not average) meeting length and session count
- Set spend alerts in all three services at 2x expected monthly cost before pilot launch
- Ensure `CloseStream` is always sent to Deepgram; leaked connections are billed silently
- Fly.io: audit all running machines and volumes monthly; delete unused resources immediately after deploys
- Use Supabase's Supavisor pooler from day 1 to avoid direct connection exhaustion as the database grows

**Warning signs:**
- Any service invoice 50%+ higher than the model predicted
- Deepgram connection count not matching session count in monitoring
- Fly.io billing showing resources that the team cannot identify
- Supabase bandwidth usage growing faster than user count (suggests a query returning too much data)

**Phase to address:** Infrastructure phase — build the cost model as a deliverable before any external service is provisioned

---

## Phase-Specific Warnings

| Phase Topic | Likely Pitfall | Mitigation |
|-------------|---------------|------------|
| iOS audio pipeline | Background audio suspension (C5) | Validate on real device with screen locked before anything else |
| GlassesService protocol | Meta Toolkit API instability (C6) | Enforce import boundary via CI lint on day 1 |
| Transcription service | Deepgram token TTL and KeepAlive (C2) | Implement session manager with explicit open/close lifecycle |
| Memory extraction | Claude hallucination of open loops (C4) | Evidence-first prompt with null-case handling; never ship without this |
| Card rendering | Information overload on display (P1) | Hard character limits in card model; 1-second user test before tester ships |
| Backend infrastructure | Supabase connection exhaustion (C7) | Supavisor pooler URL from day 1; no direct connections |
| Async architecture | Claude latency card vs. extraction (C3) | Design async split before writing any extraction code |
| Logging setup | PII in logs (T1) | SanitisedLogger wrapper before any transcript processing |
| Onboarding flow | Consent clicked through (T2), friction killing pilot (P2) | 3-screen consent walkthrough; funnel instrumentation before recruiting |
| Pilot scale-up | Operator mode scale limit (O2), different failure modes (O1) | Define graduation criteria in advance; do not recruit cohort 2 until automation is validated |
| Cost modelling | Billing surprises across all services (O3) | Build cost model at p95 before provisioning any external service |
| Privacy posture | Trust-destroying features (T3), privacy perception (P3) | Newspaper test on every feature; plain-English privacy summary for testers and contacts |

---

## Sources

- Humane AI Pin failure analysis: techresearchonline.com, digitizedproductmanagement.com, failure.museum
- Google Glass lessons: smartwareadvisors.com, from.digital
- Deepgram WebSocket error codes: developers.deepgram.com/docs/stt-troubleshooting-websocket-data-and-net-errors
- Deepgram temporary token TTL: developers.deepgram.com/guides/fundamentals/token-based-authentication
- Deepgram token expiry mid-stream discussion: github.com/orgs/deepgram/discussions/673
- Deepgram speaker diarization accuracy: github.com/orgs/deepgram/discussions/1127, github.com/orgs/deepgram/discussions/1033
- Deepgram pricing/billing: deepgram.com/pricing, brasstranscripts.com/blog/deepgram-pricing-per-minute
- Claude hallucination reduction: platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations
- Claude API latency benchmarks: kunalganglani.com/blog/llm-api-latency-benchmarks-2026
- iOS background audio restrictions: developer.apple.com/forums/tags/avaudiosession
- Supabase connection limits: supabase.com/docs/guides/database/connection-management, supabase.com/docs/guides/realtime/limits
- Supabase Supavisor: supabase.com/docs/guides/troubleshooting/supavisor-and-connection-terminology-explained
- Fly.io WebSocket gotchas: community.fly.io/t/autoscaling-is-not-triggered-on-a-pure-websocket-application, community.fly.io/t/warning-about-hard-limit-on-websocket-app
- WebSocket chunk ordering and reconnection: hexshift.medium.com, websocket.org/guides/languages/python
- Smart glasses glance UX: influencers-time.com/immersive-smart-glasses-ux-design, screenroot.com/blog/ux-for-wearables
- Meta Ray-Ban Display developer preview: developers.meta.com/blog/introducing-meta-wearables-device-access-toolkit
- Limitless/Rewind privacy lessons: techcrunch.com/2024/04/17, winbuzzer.com/2025/12/05/meta-acquires-ai-wearables-startup-limitless
- PII logging incidents: sentinelone.com/cybersecurity-101/pii-security-ai-best-practices, protecto.ai/blog/ai-data-privacy-breaches
- Wearable pilot vs. launch failure modes: goodwaytechs.com/news/enterprise-wearables, ignitec.com/insights/wearable-device-prototyping-10-mistakes
- Ambient consent and trust: simbo.ai/blog/informed-consent-in-ambient-intelligence, pmc.ncbi.nlm.nih.gov/articles/PMC8310737
