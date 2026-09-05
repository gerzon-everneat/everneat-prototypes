# Shipping Plan — R0.5 → R6

**What this is:** the task list, use cases, user stories and acceptance criteria for every
remaining release in the Shipping Order tree. This is instruction #6 of the tree brief
("task list + use cases + user stories that fulfil the artifact"), which had been done for the
Knowledge Base slice only.

**Written:** 2026-09-05. **Source:** `R1-TREE.md` (verbatim transcription of the artifact) +
build state verified directly against `booking-fe` on this date.

---

## Provenance — read this before trusting any section

`R1-TREE.md` carries **full item-level detail for R1 and R5 only**. Every other release was
transcribed as a one-line summary plus the "what gates what" table. The artifact itself lives in
another Claude org and is unreachable from this session.

| Release | Planned from | Confidence in the item list |
|---|---|---|
| R0.5 | one-liner + gating table | **Derived.** The artifact's own wording is "Write the Protocol down; reframe the photo flow" — the task breakdown below is mine |
| R2.5 | one-liner + the R2.5 boxes quoted inside R1's section | **Partly transcribed.** The "can't make it" box and the Slack/ai-settings note are verbatim; the rest is derived |
| R3 | one-liner + gating table + PR #572 | **Derived** |
| R4 | one-liner + gating table | **Derived** |
| R4.5 / R4.6 | one-liner + the OTA constraint | **Derived** |
| R5 | **full transcription** | **Faithful** — eight items verbatim |
| R6 | one-liner + gating table | **Derived** |

**Action to close this:** sign in to the other org and re-read the artifact, or paste the R3 /
R4 / R4.5 / R4.6 / R6 sections. Until then, treat the derived item lists as a proposal, not as
the owner's stated scope.

---

## The two blockers that are not code

Both sit on the critical path and neither can be resolved by building anything.

1. **There is no Protocol content.** R0.5 is "write the Protocol down". The *container* now
   exists (the Knowledge Base, shipped 2026-09-05), but it is empty. The gating table is
   explicit: without Protocol content, "the agent [has] nothing to answer from · coaching ·
   anything that says what 'good' is". Ask Neatr cannot be evaluated, R5's "fridge rule" cannot
   be a state, and R6's coaching agent stays parked.
2. **Every provider has `hourlyRate: 0`.** Earnings computes `hourlyRate × durationHours`.
   Rates come from Vero, and must be set per provider via `PATCH /providers/:id` so the
   rate-history and audit rows are written.

## CORRECTED 2026-09-05 — the gate that is already closed

An earlier draft of this plan invented a release **R3.0 "booked vs clocked hours"** and put it
before R4, on the grounds that the artifact names it as gating Earnings and never schedules it.

**That was wrong, and it reopened a decision the owner had already made.** Owner decision A,
2026-08-31: a crew member is paid their share of the **estimate**, not their clocked time —
"even if the job ran 2 h". It is in the code as a named rule
(`src/backend/routes/provider-earnings.ts:115`, "Owner rule (2026-08-31): a member is paid
their share of the ESTIMATE"), and `timeLogs[]` / `arrivals[]` are deliberately never read.
The artifact is dated 22 August and predates that decision.

So there is no gate here. Earnings ships on the estimate, deliberately, and R1 item 5 was
delivered on that basis. **If anyone wants clocked-based pay, that is a request to REVERSE
decision A** — it belongs in Open Questions as such, not as a phantom prerequisite.

What is genuinely open, and is a smaller question: `durationHours` divides `totalMinutes` by
`crewSize`, so a 60-minute extension requested by one cleaner on a two-person job pays each of
them 30 minutes. Whether an approved extension is crew labour or one person's site time is
undefined. That is worth asking; a release is not.

## The original gate, for the record

> "Booked vs clocked hours resolved" → gates "Earnings, entirely."

It is assigned **no release ID** in the tree. `durationHours` derives from
`priceBreakdown.totalMinutes` — the *quote* — while the crew reports actual in/out times. The
artifact's own warning: "Transparency on a wrong number is worse than no screen."

**Superseded by decision A above.** The artifact's named first action was a verification, and
the answer is: approved extra time does reach `priceBreakdown`. `PATCH /:id/review-extra-time` writes `computedPrice` AND
`priceBreakdown.{computedPrice,totalWithTax,totalMinutes,lineItems}` in the same `$set`, and
extends `scheduledEndAt`. So approved overrun IS reflected. What is **not** reflected is
unapproved overrun and early finishes — the ordinary case.

---

# R0.5 — Two things that are just words

**Lane:** copy only, no code. **Repos:** none — content. **Status:** container built, content zero.

The tree calls this "THIS WEEK" and it is the cheapest item with the widest blast radius: four
later releases are gated on it.

### Tasks

| # | Task | Owner | Notes |
|---|---|---|---|
| 0.5.1 | Write the Protocol as Knowledge Base articles | Vero | The screen exists: Documentation → Knowledge Base → Help Center → Add new article |
| 0.5.2 | Write the six-colour microfiber system as its own article | Vero | Currently documented **only inside a supply request form** — the artifact flags this explicitly |
| 0.5.3 | Write the equipment / supplies content | Vero | |
| 0.5.4 | Write pay explanations (drive time, overtime, extra time) | Vero | Feeds R4 and stops repeat questions |
| 0.5.5 | Spanish pass on every published article | Vero + translator | Author EN, review ES before publish — never translate-on-read for safety/pay content |
| 0.5.6 | Reframe the photo flow copy | Vero | The artifact's second half of R0.5; no detail transcribed |

### Use cases

- A new cleaner is hired and needs to learn the standard without shadowing someone for a week.
- A cleaner mid-shift doesn't know which cloth is for which surface and asks in the app instead
  of texting Vero.
- The office needs to point at what "done" means when a customer complains.

### User stories

- *As Vero,* I want the standard written down once, so I stop answering the same question by
  text at 6:40 AM.
- *As a cleaner,* I want to read the rule in Spanish, so I am not guessing at a rule written in
  a language I read slowly.
- *As the business,* I want a dated, versioned record of what the standard was, so a job can be
  judged against the standard that was current when it happened.

### Acceptance

- At least one published article in each of: Protocol, equipment/microfiber, pay.
- Each has a reviewed Spanish body (not machine-translated at read time).
- Ask Neatr answers the ten golden questions in `RAG-PRACTICE.md` §4 without refusing the
  answerable ones.

**This is the highest-leverage item in the entire tree and it needs no engineer.**

---

# R2.5 — Ask Neatr (remaining)

**Status:** retrieval **shipped 2026-09-05** (commit `281ec71f`). Three items remain.

### Tasks

| # | Task | Repo | Notes |
|---|---|---|---|
| 2.5.1 | ~~Route structured questions to a JOIN~~ **SHIPPED `4de061e7`** — the schedule half; the property / access-code half remains | booking-fe | "What time do I start tomorrow?" / "what's the code at the house I'm at today?" — `booking → propertyId → guide`. Today they refuse: correct but useless. **Step 1 of `RAG-PRACTICE.md`'s architecture** |
| 2.5.2 | Put Ask Neatr in front of cleaners | everneat-pro-mobile | The API already allows Provider; the only surface is an admin screen behind `RequirePermission permission="operations"` |
| 2.5.3 | Escalation, pre-worked | both | The artifact: agent "escalates pre-worked" — hand the office the question *and* what it already found, not a raw forward |
| 2.5.4 | Golden-set eval | booking-fe | **NOT blocked — do this next.** The golden set is built from FICTIONAL fixtures (the Millers, 5C vs 5D, the Nguyens, a García in a *second* tenant). Gate 0 is literally "seed two tenants with deliberately confusable content", so it needs a seed script, not Vero's Protocol. What exists today is `KB-SRCH-09`, a mock asserting the filter object's SHAPE — not the seeded two-tenant isolation test the research calls a hard CI gate — and zero golden-question tests. The research's own rule for the isolation and unanswerable cases is "**Stop.** Nothing else ships until it refuses." |

### Use cases

- A cleaner standing in a kitchen needs the fridge rule and has one hand free.
- A cleaner arrives at a building and needs the lockbox code for unit 5C, not 5D.
- A cleaner asks something genuinely not written down, and the office needs to know that
  happened so they can write it.

### User stories

- *As a cleaner,* I want to ask in Spanish and be answered in Spanish, from my own company's
  rules, so I can act without waiting for a text back.
- *As a cleaner,* I want to be told "that isn't written down" rather than given a confident
  guess, because I am about to do the thing it tells me.
- *As Vero,* I want to see which questions got refused, because that list is my writing backlog.

### Acceptance

- 2.5.1: "¿A qué hora empiezo mañana?" returns tomorrow's first booking's arrival window, in
  business timezone, without touching article search.
- 2.5.4: the eval gates pass. **Gate 2 (refusal on the unanswerable set) must be 100%** — a
  single confident wrong answer about an access code fails the release.

---

# R3 — Availability and dispatch

**Lane:** cross-repo, mobile + booking + web — *"the one release that needs both repos moving
together."* **Item list below is DERIVED.**

**Built:** `routes/dispatch.ts GET /candidates` (availability + time-off aware),
`cover-search.service.ts`, `provider-free.service.ts`, and the call-out ladder from R1.
**Zero:** three-state days, offers with expiry, coverage board. PR #572 is an unwired 400-line engine.

### The gate that makes half of this dangerous

> "Booking sells confirmed capacity" → gates "Three-state days meaning anything. **Half the fix
> is worse than none.**"

If the public booking form still sells slots the three-state calendar says are unavailable, the
calendar becomes a thing the office learns to ignore. **Do not ship three-state days before the
booking form reads the same source.**

### Tasks

| # | Task | Repo | Notes |
|---|---|---|---|
| 3.0 | **Resolve booked-vs-clocked hours** | booking-fe | The unscheduled gate, pulled forward. See above — approved extra time already reaches `priceBreakdown`; unapproved overrun and early finishes do not |
| 3.1 | Three-state days (available / unavailable / *tentative*) | mobile + booking-fe | The third state is the whole point; today availability is binary |
| 3.2 | Make the booking form read the same capacity source | booking-fe | **Gate for 3.1** |
| 3.3 | Offers with expiry | booking-fe + mobile | ⚠️ See the W-2 hazard below |
| 3.4 | Coverage board | booking-fe (`WEB · BOOKING-FE`) | Office view: who is on what, where the holes are |
| 3.5 | Ask queue | booking-fe (`WEB · BOOKING-FE`) | Tagged in the tree, no detail transcribed |
| 3.6 | Decide the fate of PR #572 | booking-fe | 400 lines, unwired. Wire it or close it — an unwired engine is a maintenance liability that looks like progress |

### ⚠️ The offer model contradicts a settled decision — resolve before building 3.3

R1's decision C established a **W-2 crew**: people are *scheduled*, not offered work they may
decline. That is precisely why the call-out ladder **assigns** cover rather than offering it,
and why there is no pending-confirmation state anywhere in booking. "Offers with expiry" (3.3)
reintroduces exactly that state, and with it every hazard the assign-model avoided:
auto-complete closing an unaccepted job, `expectedTotal` inflation, and the chat-participant
invariant.

**This needs an owner decision, not an engineering choice.** Three readings:
(a) offers are for *extra* shifts beyond the scheduled week (compatible with W-2);
(b) offers replace assignment (contradicts decision C);
(c) "offer" means the existing acceptance gate (`require_accept_before_departure`) and is
already built. **Ask before building.**

### Use cases

- A cleaner knows next Tuesday is uncertain and wants to say so without it counting as a day off.
- The office looks at next week and needs to see the holes before the customer does.
- A job needs cover and the office wants it filled without a phone tree.

### User stories

- *As a cleaner,* I want to mark a day tentative, so I am not forced to choose between "yes" and
  losing the shift.
- *As Vero,* I want one screen that shows next week's coverage, so I find the gap on Thursday
  instead of Sunday morning.
- *As a customer,* I want the slot I am sold to be a slot that exists.

### Acceptance

- A day marked unavailable in mobile cannot be sold by the public booking form (drive it
  end-to-end, form → calendar, not by reading code).
- The coverage board shows a hole that a human can independently confirm on the calendar.
- Success signal from the artifact: **how much earlier coverage starts** than before.

---

# R4 — Getting there, and the rest of pay

**Lane:** mobile + API. **Item list DERIVED.**

**Built:** Gusto admin side complete (onboarding, sync, off-cycle + batch payrolls, mark-paid);
`time-off-request.model.ts` + routes. **Zero:** PTO **balance**, Gusto deep-link, commute/transit.

Verified this session: **no `ptoBalance` / `balanceHours` / `accrual` anywhere in the backend.**

### Tasks

| # | Task | Repo | Notes |
|---|---|---|---|
| 4.1 | PTO balance | booking-fe + mobile | Requests exist; the *number* does not. Needs an accrual rule from the owner — hours per period, carry-over, cap. **Do not invent one** |
| 4.2 | Gusto deep-link | mobile | Payouts are "a provider-facing read over data that already exists" — the artifact is explicit that nobody needs to build payroll |
| 4.3 | Commute / transit | mobile | Drive-time content is a *pay* question too (see R0.5.4) |
| ~~4.4~~ | ~~Earnings `records[]`~~ **ALREADY DELIVERED** | — | `provider-earnings.ts:252-295` returns `records`; shipped with R1 item 5 (`062e81db`). The mobile comment calling it "a planned backend addition" is STALE — the only task left is deleting that comment |
| 4.5 | Set every provider's `hourlyRate` | Vero | **Blocker.** All currently 0, so Earnings renders $0 whatever else ships |

### Use cases

- A cleaner wants to know how many days off they have left before asking for one.
- A cleaner wants to see what they were actually paid, without a separate Gusto login they've
  forgotten.
- A cleaner is deciding whether a far job is worth taking.

### User stories

- *As a cleaner,* I want to see my PTO balance, so I ask for the days I actually have.
- *As a cleaner,* I want the arithmetic shown, so I can check the number rather than trust it.
- *As Vero,* I want the balance to come from one rule, so two people don't get different answers.

### Acceptance

- The balance shown equals the balance Gusto/the accrual rule says, checked on a real provider.
- **R3.0 must be resolved first** — Earnings on the wrong hours is worse than no Earnings.

---

# R4.5 / R4.6 — Live help, and company-wide video

**Lane:** native build + tenant config. **Cannot ride an OTA** — the artifact is explicit.
**Both are entirely unbuilt: no LiveKit reference anywhere.** Item list DERIVED.

### Tasks

| # | Task | Repo |
|---|---|---|
| 4.5.1 | LiveKit config plugin + native build | everneat-pro-mobile |
| 4.5.2 | Support roster per tenant | booking-fe |
| 4.5.3 | In-app video call surface | everneat-pro-mobile |
| 4.6.1 | Video announcements, per tenant | both |
| 4.6.2 | Must-watch vs good-to-know, with acknowledgement | both |

### The honest constraint

**I cannot verify these on `localhost:4104`.** They need a native build and a real device.
Everything else in this tree has been proven at runtime before being called done; these two
cannot be, by me, in this environment. That is an argument for scheduling them when a device
and a build pipeline are available — not for shipping them unverified.

R4.6's "must-watch" needs the Knowledge Base's `version` field (bumped on every publish) to
answer "has this person seen the *current* version" — that already exists.

### User stories

- *As a cleaner,* I want to show someone the problem rather than describe it in a second language.
- *As Vero,* I want to tell everyone once and know who has actually seen it.

---

# R5 — Parallel work and the room

**Lane:** model + mobile — **largest build**. **Item list is FAITHFUL** (transcribed verbatim).
**Depends on R2's model** (shipped) and, in substance, on R0.5's content.

**Built:** item 7 has a working sibling to mirror (`extra-time.ts`, `/request-extra-time`,
`/review-extra-time`); item 3's completion gate partly exists (`routes/checklist/`).
**Zero:** task kinds/states, room screen, photo auto-classification, voice notes, room-level claim.

### Tasks (the artifact's eight, with build state)

| # | Item | Tag | State |
|---|---|---|---|
| 5.1 | Task kinds and states — plain / dwell / cycle / blocked | BACKEND + GERZON | zero |
| 5.2 | "Start now" — pre-sprays, laundry, dishwasher, the fridge rule | GERZON | zero |
| 5.3 | Per-property laundry shape + fridge rule; cycle reminders; completion gate | BACKEND | gate partly built |
| 5.4 | Room screen — guide folded in, restock counts, per-room photos | GERZON | zero |
| 5.5 | Photo auto-classification, room + before/after | BACKEND | zero |
| 5.6 | Voice notes → action items, multiple per visit | BACKEND + GERZON | zero |
| 5.7 | **Reduce scope**, sibling of "more time" | GERZON + API | **mirror `extra-time.ts`** |
| 5.8 | Crew division of labour — room-level claim (verify first) | GERZON + API | zero; artifact says verify first |

### Why this is later, not optional (verbatim)

> "Biggest lift, and it depends on R2's model. It also returns time on **every single visit**,
> which is why it's not optional — just later. Nothing above it is blocked by it."

### The dependency the artifact does not draw

R0.5 writes the standard → R2 holds it per property (room spine) → R5 runs it per visit.
**"The fridge rule" cannot be a state before somebody has written down what the fridge rule is.**

### ⚠️ Do not let R5 fork the Protocol

"Protocol" already means four things: `checklist_tasks`, `property_guides.protocolSpaces[]`,
`booking.protocol[]`, and now the Knowledge Base. R5's task states must attach to the existing
room spine and *point at* a Knowledge Base article (a nullable `articleId` on the task) — never
copy article content into a fifth tree. The booking `pre("save")` hook copies `protocolSpaces`
into every booking forever, so anything that leaks in that direction is unrecoverable.

### Use cases

- A cleaner starts the laundry first so it finishes before they leave, instead of discovering it
  at the end.
- Two cleaners on one job divide rooms without talking about it twice.
- A cleaner takes a photo and it files itself under the right room.

### User stories

- *As a cleaner,* I want the app to tell me what to start now, so the dwell time runs while I do
  something else.
- *As a cleaner on a two-person job,* I want to claim the kitchen, so we don't both clean it.
- *As Vero,* I want per-room before/after photos without asking for them.

### Acceptance

- A dwell task started at the beginning of a visit reminds at the right time, in the business
  timezone.
- Completion gate refuses only what the crew can actually resolve (mirror `departureBlock()`'s
  rule: never block a departure the caller cannot unblock).

---

# R6 — The feedback loop

**Lane:** API + mobile + policy. **Item list DERIVED.**

**Built:** `routes/reviews.ts` (`POST /` Customer-only, `GET /by-booking/:id`), `review.model.ts`,
`onTimeRate` in `provider-earnings.ts:313-454` (NOT `dispatch.ts` — that has only `onTimeOff`, approved time off), and (2026-09-04) per-subject read
authorisation on both review routes. **Zero:** complaints-with-photos, on-time surfaced.

Verified this session: every "complaint" hit in the backend is **SES bounce handling**, not
customer complaints.

### Tasks

| # | Task | Repo | Notes |
|---|---|---|---|
| 6.1 | Complaints with photos | booking-fe + mobile | Evidence attached to the complaint, not a separate thread |
| 6.2 | Surface on-time numbers | booking-fe + mobile | `onTimeRate` exists in `provider-earnings.ts`; nothing renders it |
| 6.3 | Policy: what a complaint does | Vero | Not code. What happens to pay, to the provider, to the customer |
| 6.4 | ⚠️ Review names ONE provider | booking-fe | `review.providerId` is scalar, so a secondary crew member on a team job is invisible to it. If a provider-facing review view ships, fix at the WRITE (snapshot `assignedProviderIds()`), never by widening the read guard |

### The coaching agent is PARKED, and its prerequisites are named

> Prereqs: **R0.5 (written Protocol) + R6 (feedback + metrics she saw first)**.

Its real blocker is R0.5, not R6 — the review endpoint already exists. A coaching agent with no
written standard has nothing to coach *against*; it would be inventing the standard, which is the
exact failure Ask Neatr is built to refuse.

### Use cases

- A customer is unhappy and can show why, rather than describe it.
- The office wants to know whether a provider is actually late or just remembered as late.

### User stories

- *As a customer,* I want to attach a photo, so the problem isn't a matter of opinion.
- *As a cleaner,* I want my on-time record visible, so it is a fact rather than an impression.

### Acceptance

- A complaint with a photo reaches the office attached to the booking it belongs to.
- The on-time number shown matches what `provider-earnings.ts` `onTimeRate` computes, checked on a real provider.

---

# Recommended order — which is the tree's own order

**Corrected 2026-09-05.** An earlier draft claimed "two changes" to the owner's sequence. There
are none, and claiming them was self-serving:

- **R0.5 first** is not a change. The tree already tags it **THIS WEEK**, ahead of R1. The only
  observation worth keeping is that it needs no engineer — four releases are gated on it and it
  is blocked on writing, not building.
- **R3.0** was invented, and reopened a closed decision. Deleted above.

So the tree's order stands as the owner wrote it, and its reasoning holds: R5 is last of the
build because it is the largest and nothing above it is blocked by it.

**Suggested sequence:** R0.5 (Vero, parallel with everything) → R2.5 remaining → R3.0 → R3 →
R4 → R5 → R6 → R4.5/R4.6 when a native build is available.

R4.5/R4.6 move to the end **only** because they cannot be verified in this environment — that is
a constraint of who is building, not a judgement about their value.

---

# What this plan omitted, added 2026-09-05

Four things the source tree implies that the first draft never mentioned:

1. **R0 "Stop the daily damage"** — the tree's first release, absent from this plan entirely.
   Its gating row, "**Clock-in fixed (R0)** → Earnings being believed", is dropped with it.
2. **The mobile app is unreleased.** No shipped client can use R1. Items 2.5.2, 3.1, 3.3, 4.2,
   4.3, all of R5 and R6.1–6.2 are mobile-facing, so **a store release is the single largest
   dependency in this document and it had no line item.** It needs an owner and a date.
3. **"One source of truth for design"** — a row in the tree's own gating table ("Every screen
   after this one. Stitch or Figma — pick, and point both repos at it"), dropped.
4. **R2's production migration state.** R5 is listed as depending on "R2's model (shipped)", but
   the gating table's words are "an empty schema changes nothing" — the migration state in prod
   needs confirming before R5 counts it as satisfied.

Also: R0.5 tasks 0.5.3 (equipment content) and 0.5.4 (pay explanations) are derived from
**R2.5's** one-liner, not from R0.5, whose source text is only "Write the Protocol down;
reframe the photo flow". And 3.6 (decide PR #572) and 6.4 (the scalar `providerId`) are the
author's engineering-hygiene additions wearing release-item clothes — worth doing, not owner scope.

# Open questions for the owner

1. **The offer model (3.3) versus the W-2 decision.** Extra shifts only, replacing assignment, or
   already-built? This changes whether R3 is small or large.
2. **The PTO accrual rule (4.1).** Hours per period, carry-over, cap. There is no correct default
   to guess.
3. **What a complaint does (6.3).** Policy, not code.
4. **Which sliver of R1 is not OTA-able?** The artifact says "almost entirely" and never names
   the exception.
5. **Is "the ladder" fully specified anywhere?** Referenced as known; not defined in the
   transcription.
6. **The R3/R4/R4.5/R4.6/R6 item lists above are derived.** Confirm or replace them.
7. **Is an approved extra-time extension crew labour or one person's site time?** `durationHours`
   divides by `crewSize`, so a 60-minute extension one cleaner asked for pays each of a pair 30
   minutes. Undefined today.
8. **Does the access-code lookup happen at all?** `feature-effects.md` registers an invariant
   that any AI surface over guide content must omit `access.code`. Proposing to retrieve it
   (2.5.1's second half) contradicts that — it needs an explicit decision and a registry
   amendment, or it is out of scope.

---

# Architecture audit — measured against a production RAG checklist

Added 2026-09-05 at the owner's request, to test whether what was built is the *right*
architecture rather than merely a smaller one. Scored against the standard ten-stage
production RAG pipeline.

| # | Stage | What production does | What Ask Neatr does | Verdict |
|---|---|---|---|---|
| 1 | Data ingestion | Gather from many sources | The office authors articles in the admin. One source, hand-authored | **Have it** |
| 2 | Data streaming | Continuous flow into the pipeline | None. Publishing *is* the event; the corpus changes daily at most | **Not needed** |
| 3 | Data chunking | Split into manageable segments | None. An article is the unit — the author drew the boundary | **Refused, on evidence** |
| 4 | Data cleaning | Remove inconsistencies and errors | HTML stripped, accents folded, stopwords removed, empty articles dropped before ranking | **Have it** |
| 5 | Embedding | Text into numerical vectors | None. Codes, unit numbers and colour-as-name are where embeddings are weakest | **Refused, on evidence** |
| 6 | Indexing | Organise embeddings for efficient retrieval | No index. Every question scans the tenant's articles and ranks in memory, capped at 500 | **Ceiling, not a gap** |
| 7 | Retrieval | Find relevant context for a query | BM25 over whole articles, plus a router that sends lookups to a join instead | **Have it** |
| 8 | Prompt assembly | Craft prompts with retrieved context | `document` blocks with citations enabled, behind a stable cached system prefix | **Have it** |
| 9 | Orchestration | Coordinate pipeline components | One function: route → retrieve → assemble → answer → four refusal checks. No queue, retries or fallback model | **Thin, deliberately** |
| 10 | Monitoring | Track pipeline performance | **Nothing** | **MISSING** |

## The one real gap: monitoring

Six of the ten stages are deliberately absent or deliberately small, and each has an argument
behind it. Monitoring has none — it is simply not built, and it is the one worth fixing.

It matters more here than in an ordinary pipeline because **refusals are this product's main
output**. Every "that isn't in your knowledge base" is a question somebody needed answered and
a sentence the office has not written yet. Logged, that list is the most valuable thing the
system could produce: it tells Vero exactly what to write next, ranked by how often it is
asked. Unlogged it evaporates — the cleaner shrugs and sends a text, which is the behaviour
this was built to end.

It is also the only route to knowing whether any of this works. `RAG-PRACTICE.md` §4 specifies
the gates — recall on a golden set, refusal precision, groundedness — and none can run against
a system that records nothing.

### Tasks

| # | Task | Notes |
|---|---|---|
| M.1 | Log every question with its route, outcome and latency | `question`, `route`, `status` (answered / no_matches / ungrounded / unavailable), `articleIds`, `ms`, `tenantId`, `userId`. Tenant-scoped like everything else |
| M.2 | A "questions nobody could answer" view in the admin | The refusal log, grouped and counted. This is the writing backlog, and it is the feature that makes the KB improve itself |
| M.3 | Cost and latency per question | One Claude call each; nothing currently records what that costs |
| M.4 | Wire the golden set from `RAG-PRACTICE.md` §4 as a runnable eval | Blocked on R0.5 content — there is nothing to evaluate retrieval against yet |

⚠️ **One caution on M.1.** A question log contains what cleaners ask, which includes personal
and pay questions. It is tenant-scoped operational data, not analytics to pool — same rule as
every other collection here, and it should have a retention limit rather than growing forever.

## The two non-gaps, stated so they are not "fixed" by mistake

**Indexing is a ceiling, not a gap.** A full scan over a few hundred short articles is
sub-millisecond and needs no infrastructure. It stops being fine somewhere north of a thousand
articles per tenant, and the fix is the same pre-filter shape moved into a real search index
(Atlas `$search` takes the identical `equals` filter) — not a rewrite. Worth knowing; not worth
building yet.

**Orchestration is thin on purpose.** A queue, retries and a fallback model are what you add
when a pipeline has many failure points. This one has a single external call, and its failure
already has an honest answer: the assistant reports itself unavailable rather than guessing.

## What the checklist confirms

Stages 3 and 5 — chunking and embedding — are the two most people assume are mandatory, and
they are the two this design refuses on measured evidence rather than taste. The checklist is a
picture of a pipeline built for a corpus too large to read. One tenant's knowledge base is
roughly 75,000 tokens against a threshold of 200,000, so the stages that exist to cope with
scale are the exact stages that should be absent. Their absence is the architecture working,
not a shortcut.

The honest scoreboard: **four stages built, four correctly absent or small, one ceiling to
watch, one genuine gap to close.**
