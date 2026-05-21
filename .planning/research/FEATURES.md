# Feature Landscape: Rapport — Wearable AI Conversation Memory

**Domain:** Ambient wearable AI / relationship intelligence / meeting-context assistant
**Researched:** 2026-05-21
**Confidence:** HIGH (competitive landscape), MEDIUM (Rapport-specific differentiators)

---

## Competitive Baseline

Products surveyed:
- **Limitless Pendant** (acquired by Meta Dec 2025) — ambient audio, post-meeting summaries, speaker ID
- **Humane Ai Pin** (dead) — voice-first ambient AI, no display, overheating, subscription fatigue
- **Google Glass Enterprise** — monocular display, hands-free workflows in manufacturing/healthcare
- **Bee wearable** ($50) — lifestyle memory narratives, shirt-clip ambient recorder
- **Omi** (open-source) — developer-focused always-on capture, data-ownership positioning
- **Granola / Otter.ai / Read.ai** — software-only meeting intelligence, bot-drop or local mic
- **Affinity / Folk** — relationship intelligence CRM for VCs, contact enrichment

Rapport's competitive moat: the only product that delivers person-specific context *on the glasses display* at the moment of meeting — not in a phone tab, not a post-meeting PDF.

---

## Functional Area 1: Identity / Person Management

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Person record per contact | You cannot build memory without a subject to attach it to | Low | Supabase row per person; keyed by calendar attendee email |
| Name + company display | Minimum useful card content | Low | Derived from calendar event attendee list |
| Manual record creation / edit | Calendar misses many people (coffees, hallway introductions) | Low | iOS form; pinch-tag flow triggers creation prompt |
| Duplicate detection | Calendar email vs spoken name vs manual entry collisions cause memory fragmentation | Medium | Fuzzy match on name + company; prompt user to merge |
| Per-person memory wipe | Privacy Charter non-negotiable; also trust signal to the wearer | Low | Single DELETE cascade in Supabase |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| "One human fact" field | The detail that makes someone feel remembered — a kid's name, a marathon they ran. No CRM does this well; they all do deal stage instead | Low (storage), Medium (extraction quality) | Claude prompt is the key; must reliably extract personal facts vs business facts |
| Open loop / promise tracking | "I owe them an intro" is the most expensive thing to forget in VC/BD. No ambient wearable tracks this today | Medium | Requires Claude to distinguish commitments vs observations. False positive rate matters |
| Freshness signal on facts | Showing a fact from 3 years ago is worse than showing nothing | Medium | Timestamp on each memory fragment; decay weight in card selection |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Facial recognition / biometric ID | Privacy Charter: out forever. Creates surveillance product perception that kills trust with every user in earshot | Calendar, spoken name, pinch-tag only |
| Auto-linking to LinkedIn / social scraping | Legal exposure (scraping ToS), privacy erosion, and GIGO — scraped data is stale | Let user add context manually; add LinkedIn import (with OAuth) in v2+ |
| "Relationship score" or engagement metrics | Gamifies relationships, feels manipulative to beachhead users who have strong autonomy values | Surface facts, not scores |
| Contact graph / org chart features | Scope creep; adds privacy surface; not useful at the moment of a glance | Out of scope until validated need |

---

## Functional Area 2: Meeting Detection

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Google Calendar integration + attendee parsing | Core trigger for the glance card; every calendar-centric professional expects this | Low | EventKit / Google Calendar API; already in v0.1 scope |
| "Meeting starting soon" pre-card (T-minus window) | The card must appear *before* the handshake, not after 3 minutes of conversation | Low | iOS background task firing at configurable lead time (default: 2 min before) |
| Multi-attendee handling | A meeting with 4 people needs to show the most relevant person, not error out | Medium | Heuristic: new person = higher priority; most recent open loop = tiebreak |
| Manual pinch-tag trigger | Covers non-calendar encounters: corridor, conference floor, impromptu call | Low | Neural Band pinch = session start; already in v0.1 scope |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| "Who haven't I seen in a while" surfacing | Proactive re-engagement before you lose a relationship — no wearable does this | Medium | Background job, not glance card; notification or iOS widget |
| Conference/bulk-mode | At a conference, the user meets 30 people in 2 hours. Detection needs to be fast and low-friction | High | Out of scope for v0.1; flag for later milestone |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Always-on meeting detection (microphone hot-word) | Battery drain, privacy exposure, two-party consent risk in all-party states | Calendar-triggered + explicit pinch; never passive wake-word |
| Auto-detecting meeting end from silence | Brittle, annoying false positives (bathroom break mid-meeting) | User dismisses card or fixed duration auto-fade |

---

## Functional Area 3: Audio Capture

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Session-scoped audio capture | Memory only builds if audio is captured | Low–Medium | WebSocket stream to backend; Meta Toolkit native path required for mic access |
| Streaming transcription with speaker labels | Raw audio is useless without text; speaker labels required to attribute "I'll send you that deck" correctly | Medium | Deepgram Nova-3 with diarization; already in v0.1 scope |
| Transcript stored transiently, audio discarded | Privacy Charter: raw audio not persisted unless user opts in | Low | Discard after Deepgram callback; log session ID only |
| Session start/stop control | User must be able to start and stop recording deliberately | Low | Pinch-start; auto-stop after configurable idle timeout |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Glasses microphone (not phone) | Closer to the speaker = better SNR in loud environments like conference rooms and restaurants | Low (hardware) | Dependent on Meta Toolkit mic access; verify in developer preview |
| "Consent mode" verbal prompt | User says "I'm recording this meeting for notes" — audible to both parties. Reduces two-party consent risk and builds social norm | Low | Optional setting; prompt text is configurable |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Always-on ambient capture (Limitless/Bee model) | All-party consent exposure in 12 US states; social trust destruction if others notice; battery drain | Session-scoped only, triggered by calendar or pinch |
| Storing raw audio as a "memory vault" | Attractive technically; catastrophic legally and for trust. Limitless never shipped this prominently either | Transcript-only; audio is a transport medium, not a product |
| Real-time transcription visible to wearer mid-conversation | Distraction; reading a scrolling transcript while talking to someone is rude | Post-meeting only for v0.1; glance card shows derived facts, not transcript |
| Recording indicator light suppression | California SB 1130 incoming; tampering with recording indicators is an explicit violation | Always honor hardware indicator; document it in consent flow |

---

## Functional Area 4: Memory / Intelligence (AI Pipeline)

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Post-meeting summary | Expected baseline from every meeting intelligence product in 2026 | Low | Claude Sonnet 4.6; already in v0.1 scope |
| Open loop extraction | The differentiating memory signal; must work reliably | Medium | Prompt engineering is the primary risk — see Pitfalls |
| Human fact extraction | The differentiating warmth signal | Medium | Needs examples in prompt; "kids, hometown, hobby, recent trip" schema |
| Idempotent re-extraction | If Claude changes or the prompt improves, re-run on existing transcripts without creating duplicates | Medium | Version field on memory records; re-run pipeline flag |
| Memory deduplication | Second meeting with same person should update, not duplicate, their facts | Medium | Merge logic: same field updated = overwrite; new field = append |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Open loop resolution detection | "Did you send that deck?" — if the transcript contains evidence the loop was closed, auto-mark it resolved | High | Requires cross-meeting context; hard NLU task; flag for v0.2 |
| Confidence scoring on facts | A fact heard once in passing ("I think my daughter...") vs confirmed explicitly ("Yes, Emma is 7") should be weighted differently | Medium | Add confidence field to memory schema; prompt Claude to score |
| Human fact categories with schema | Structured extraction (family, sports/hobbies, recent travel, health, food) yields better card selection than free-text blob | Medium | JSON schema in Claude response format |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Sentiment analysis / relationship health scoring | Feels surveillance-ish; prone to false negatives that feel insulting ("relationship health: 43%") | Facts and loops only |
| Auto-generated follow-up emails | Crosses into agentic territory; v0.1 must validate the memory layer works before adding action layer | Show the card; let the human decide what to do |
| Real-time card updates mid-conversation from live transcript | Increases latency, complexity, and distraction. Post-meeting is correct default | Post-meeting only for v0.1 |
| Surfacing negative observations ("They seemed disinterested") | Highly subjective; could create confirmation bias or sour relationships based on a bad day | Positive/neutral facts only |

---

## Functional Area 5: Glance Card UX

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| 3-line card format | Hardware constraint: Meta Ray-Ban Display is monocular, ~1 second surface, 3 lines then fade. This is not optional | Low | Line 1: Name. Line 2: Open loop. Line 3: Human fact |
| Auto-fade after ~1 second | Persistent overlay is distracting and socially intrusive | Low | Toolkit display duration API |
| Calendar-triggered card push | Card appears before/at meeting start; must not require user to open phone | Low | iOS background task; already in v0.1 scope |
| "No data" graceful state | First meeting with someone: show name only. Never show an empty card with placeholders | Low | Conditional rendering based on memory record completeness |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Content selection logic (which fact / which loop) | With 5 facts on file, the card must show the *most relevant* one. Staleness, recency, and category weighting determines this | Medium | Algorithm: recency-weighted random sample within category, open loop always wins if < 30 days old |
| Pinch-to-refresh (next fact) | User saw the card but wants to see a different fact. One pinch cycles to next | Low | Single interaction; Neural Band input |
| "Meeting just ended" acknowledgement card | 30 seconds after session stop: "Memory updated for [Name]" — reinforces that the system is working | Low | Positive feedback loop; builds trust in the pipeline |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Scrollable or paginated card | Porting phone UI to glasses (the cardinal sin per PROJECT.md). Glasses are not a display; they are a glance surface | 3 lines max, then gone |
| Notification-style persistent badge | Creates always-visible overlay; socially intrusive; burns battery | One-shot fade-in/fade-out per trigger event |
| Card on demand (user-initiated lookup) | Requires user to think about the app during the conversation, defeating the purpose | Automatic calendar trigger + pinch-tag only |
| Map, photo, or icon elements | Non-text content on a monocular 600px display is illegible at glance distances | Text only |
| Showing meeting agenda or notes | That's a phone app feature. Glasses surface contextual facts, not documents | |

---

## Functional Area 6: Privacy Controls

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Per-person data wipe | Privacy Charter: mandatory. Also the primary trust signal that the wearer is in control | Low | DELETE cascade; already in v0.1 scope |
| Global data wipe | Full account reset without deleting account | Low | Truncate all memory tables for user_id |
| Audio discard confirmation | User can verify raw audio is not retained | Low | Session log shows "audio_discarded_at" timestamp |
| Recording session transparency | User knows exactly when sessions were started and stopped | Low | Session history screen in iOS app |
| Consent-first onboarding | Legal and ethical floor; no recording before explicit consent is given | Low | iOS permission modal + in-app consent screen |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| "Third party" data handling disclosure | The person *being* remembered hasn't consented. Rapport should be explicit about what data is derived vs directly captured | Low (policy), Medium (UI) | In-app explainer: "We store derived facts, not recordings, about people you meet" |
| Granular retention controls | Default 12 months per Privacy Charter; user can set shorter | Low | Per-user retention_days setting in Supabase |
| Export / portability | Data portability builds trust; "you can leave and take your data" | Medium | JSON export of all person records; v1 feature |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Opt-out rather than opt-in for recording | Two-party consent states require consent; opt-out recording is both illegal and socially toxic for a product targeting privacy-conscious founders | Explicit session-scoped opt-in only |
| Sharing memory records with other users ("network CRM") | Turns private relationship notes into a shared surveillance network; destroys trust immediately | Single-user memory; explicit sharing is v3+ if ever |
| PII in logs | Violates Privacy Charter; creates breach liability | Log session IDs and event types only; no names, no transcript fragments |
| Selling or training on user data | Kills product in VC/founder circles instantly; the ICP talks to each other | Explicit "no training on your data" commitment in ToS |

---

## Functional Area 7: Onboarding

### Table Stakes

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Calendar OAuth connect | The product doesn't work without it; must be the first screen | Low | Google OAuth + EventKit; already in v0.1 |
| Glasses pairing flow | Users need to confirm their Ray-Ban Display is connected | Low | Meta Toolkit device status check |
| First card confirmation | Show a test card so user sees it works before their first real meeting | Low | Wizard-of-Oz operator push for v0.1 |
| Empty state handling | New users have zero memory records. App must explain what will happen next, not show an empty list | Low | Onboarding skeleton state with explainer copy |

### Differentiators

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| "Seed your first person" flow | Cold start problem: user has no memory records. Guide them to manually add 1–3 important contacts so the product is immediately useful | Low | Form-based manual add with human fact prompts |
| Post-first-meeting celebration | After their first meeting produces a memory record: "Your first memory was created for [Name]" — closes the feedback loop | Low | Post-meeting push notification |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Contact list import / phone book sync | Privacy landmine (importing data about third parties who haven't consented); also GIGO — phone contacts are stale | Calendar attendee list only; manual add for others |
| Lengthy onboarding tutorial | Beachhead users (founders/VCs) are impatient; they will abandon | 3 screens max: consent, calendar, glasses pair. Then get out of the way |
| Requiring memory records before showing value | The empty state is a retention killer. Operator mode for v0.1 solves this by manually pushing a card before the pipeline is trusted | |

---

## Functional Area 8: Operator / Admin Mode

### Table Stakes (v0.1 Pilot-Specific)

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Operator card composition UI | Human pilot can write and push a card to a tester's glasses — Wizard-of-Oz validation | Low | Already in v0.1 scope; web or admin panel |
| Tester management (add/remove pilot users) | Controlled 5–10 person pilot requires enrollment management | Low | Supabase admin role |
| Session log viewer | Operator needs to see which sessions were captured, transcribed, analyzed | Low | Session table read view; no transcript content |

### Differentiators (v1+)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| Prompt experimentation tooling | Operator can test different Claude prompts against the same transcript to improve extraction quality | Medium | Flag for v1; critical for product iteration velocity |
| Tester feedback channel | Tester can rate each card (helpful / not helpful) with one pinch pattern | Medium | Requires a second gesture + feedback schema; v1 |

### Anti-Features

| Anti-Feature | Why Avoid | What to Do Instead |
|--------------|-----------|-------------------|
| Operator can read transcript content | Privacy Charter: operators must not see PII; only IDs and events | Operator sees session_id, status, timestamp only |
| Bulk card push to all testers | If a card is wrong, blast radius is all testers; kills trust | Individual tester targeting only |

---

## Feature Dependencies

```
Calendar OAuth
  └── Meeting detection
        └── Pre-meeting card push (glance card)
        └── Audio session trigger

Audio capture (Toolkit native path)
  └── Deepgram transcription
        └── Speaker diarization
              └── Claude memory extraction
                    ├── Open loop record
                    ├── Human fact record
                    └── Summary record
                          └── Glance card content selection
                                └── Display card (Toolkit display API)

Person record (manual or calendar-derived)
  └── Memory record (1:many)
        └── Glance card content

Neural Band pinch
  ├── Session start/stop
  └── Pinch-to-refresh (next fact on card)
```

---

## What Competitors Got Wrong — Rapport Must Avoid

| Competitor | Mistake | Rapport's Avoidance |
|------------|---------|-------------------|
| Humane Ai Pin | Tried to replace the phone; built a general assistant instead of solving one specific problem well | Rapport solves exactly one problem: knowing who you're meeting and what you owe them |
| Humane Ai Pin | Cloud latency, overheating, $699 + $24/month subscription model | Single-purpose, phone-resident pipeline; no standalone hardware subscription |
| Limitless Pendant | Always-on ambient capture; two-party consent exposure; no per-person context at moment of meeting | Session-scoped recording; person-specific card surfaced at trigger moment |
| Limitless Pendant | Post-meeting summary as the primary output — no pre-meeting context | Pre-meeting glance card is the primary output; summary is a side effect |
| Google Glass (consumer) | No clear target user or problem; "glassholes" social perception from always-on camera | Named target ICP (founders/VCs); no camera used in Rapport; recording has indicator |
| Bee / Omi | Lifestyle narrative / open-source complexity; no meeting-specific card UX | Meeting-specific, calendar-triggered, person-specific — not a general life logger |
| Every CRM (Salesforce, HubSpot) | Surface context in a tab nobody opens during the meeting | Surface at the moment of contact via glasses; zero context-switching required |
| Granola / Otter | Post-meeting bot or phone app; you have to look at your phone to get context | Glasses display = ambient; phone stays in pocket |

---

## MVP Feature Set (v0.1 Pilot)

### Must Build (v0.1)

1. Google Calendar connect + attendee parsing
2. Pre-meeting glance card push (3 lines: name, open loop, human fact)
3. Audio session: pinch-start, Deepgram transcription, discard audio
4. Claude post-meeting extraction: summary + open loops + human facts
5. Person record + memory record storage (Supabase)
6. Operator card composition + push (Wizard-of-Oz)
7. Per-person and global wipe
8. Consent-first onboarding (3 screens)
9. "Seed your first person" manual add flow

### Defer (Post-v0.1)

| Deferred Feature | Reason |
|-----------------|--------|
| Live mid-conversation card updates | Post-meeting only for v0.1; already in Out of Scope |
| Open loop resolution detection (cross-meeting) | Hard NLU; validate basic extraction first |
| Confidence scoring on facts | Nice to have; adds schema complexity before value is validated |
| Conference/bulk-mode (30 people in 2 hours) | Out of scope for 5–10 person pilot |
| "Who haven't I seen in a while" notifications | Background job infrastructure; defer until core loop is validated |
| Export / data portability | v1 after retention is validated |
| Pinch-to-refresh (next fact) | Low-effort but skippable for 5-person pilot |
| Tester card feedback (helpful / not helpful) | v1 after card content pipeline is stable |

---

## Sources

- [Limitless Pendant FAQ](https://help.limitless.ai/en/articles/9124757-pendant-faq) — speaker identification, open loops behavior
- [Limitless vs Bee vs Omi comparison](https://www.umevo.ai/blogs/ume-all-posts/limitless-vs-bee-vs-omi-the-wearable-ai-showdown) — ambient wearable feature landscape
- [Humane Ai Pin failure analysis](https://www.unite.ai/what-went-wrong-with-the-humane-ai-pin/) — what not to build
- [Google Glass Enterprise lessons](https://nsflow.com/blog/google-glass-enterprise-edition-2-main-features-use-cases-benefits) — monocular display UX, niche positioning
- [Two-party consent and smart glasses](https://www.workplaceprivacyreport.com/2025/12/articles/artificial-intelligence/the-hidden-legal-minefield-compliance-concerns-with-ai-smart-glasses-part-2-two-party-consent-and-ai-note-taking/) — legal compliance requirements
- [Meta Ray-Ban Display developer capabilities](https://developers.meta.com/blog/introducing-meta-wearables-device-access-toolkit/) — platform constraints
- [AI wearable privacy frameworks](https://www.frontiersin.org/journals/digital-health/articles/10.3389/fdgth.2025.1431246/full) — trust and consent design
- [Best personal CRM tools 2026](https://wavecnct.com/blogs/personal-crm) — relationship intelligence feature baseline
- [Granola for VCs](https://meetingnotes.com/blog/best-ai-meeting-notetakers-for-venture-capital-firms) — meeting intelligence ICP validation
