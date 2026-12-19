# Shipping Order — "Ten releases, smallest first."

**Source:** Claude artifact "Shipping Order (Copy)" — `EVERNEAT PRO · HOW THE IMPROVEMENTS LAND`
**Dated:** 22 Aug 2026
**Reads with:** `Two Chairs` · `the prototype` · `HANDOFF.md`

> Everything found across the audits, sequenced by **what unblocks what** and by how it ships. Bugs and copy go out this week over the air. The model migration gates most of the rest, so it goes third, not last. Coaching is parked with its prerequisite named.

---

# Full release tree

| ID | Title | Tag | Lane | One-liner |
|---|---|---|---|---|
| **R0** | Stop the daily damage | THIS WEEK | OTA, no backend | Reported defects + free wins from data already stored |
| **R0.5** | Two things that are just words | THIS WEEK | Copy only, no code | Write the Protocol down; reframe the photo flow |
| **R1** | The three states, the kit, and pay that works | **NEXT** | **Mobile + API, small endpoints** | Call-out / running late / assignment accepted become real states; kit request ported; earnings shown |
| **R2** | The guide, properly | THEN | Model migration + content import | `property-guide.model.ts` migration + Google Docs import |
| **R2.5** | Ask Neatr — the chat answers first | THEN | Agent + retrieval, needs R2 content | Agent answers from guide/equipment/Protocol/schedule/pay; escalates pre-worked |
| **R3** | Availability and dispatch | THEN | Cross-repo: mobile + booking + web | Three-state days, offers with expiry, coverage board |
| **R4** | Getting there, and the rest of pay | THEN | Mobile + API | PTO balance, Gusto deep-link, commute/transit |
| **R4.5** | Live help, in the app | AFTER | **Native build** + tenant config | LiveKit native video, support roster per tenant |
| **R4.6** | Company-wide, for people who don't read | AFTER | Rides the video build, per tenant | Video announcements, must-watch vs good-to-know |
| **R5** | Parallel work and the room | AFTER | Model + mobile — **largest build** | Task kinds/states, room screen, photo auto-classification |
| **R6** | The feedback loop | AFTER | API + mobile + policy | Customer-review endpoint, complaints with photos, on-time numbers |
| **—** | The coaching agent | **PARKED** | Its own product | Prereqs: R0.5 (written Protocol) + R6 (feedback + metrics she saw first) |

## What gates what (verbatim table)

| THIS HAS TO LAND FIRST | OR THESE WAIT |
|---|---|
| **Clock-in fixed** (R0) | Earnings being believed. Hours have to be right before showing the arithmetic helps |
| **Booked vs clocked hours resolved** | Earnings, entirely. Showing the math on the wrong number is worse than showing nothing |
| **Guide model migration** (R2) | Equipment · laundry · restock counts · room spine · translate-on-read |
| **Docs import** (R2) | Vero stopping the daily instruction texts — an empty schema changes nothing |
| **Booking sells confirmed capacity** (R3) | Three-state days meaning anything. Half the fix is worse than none |
| **Guide + Protocol content** (R0.5, R2) | The agent having anything to answer from · coaching · anything that says what "good" is · the ladder whenever it returns |
| **Review endpoint** (R6) | The rating stat · complaints with evidence · the coaching agent entirely |
| **One source of truth for design** | Every screen after this one. Stitch or Figma — pick, and point both repos at it |

---

# R1 — full detail

**Header:** `R1` · tag **NEXT** · lane note: **"Mobile + API / small endpoints"**
**Title:** *The three states, the kit, and pay that works*

## Items (all five tagged `GERZON + API`)

| # | Item (verbatim) | Owner tag |
|---|---|---|
| 1 | **"I can't make it today" — Neatr redispatches through the ladder, then notifies Vero.** She reviews, she doesn't decide | GERZON + API |
| 2 | **Running late** — a state with an ETA; customer told once, timeline shifts | GERZON + API |
| 3 | **Assignment accepted** — visible, with escalation when it isn't | GERZON + API |
| 4 | **Kit request** — the form exists; port it, translate it, add status | GERZON + API |
| 5 | **Earnings working** — chart, payouts, arithmetic shown | GERZON + API |

## WHY TOGETHER

> All three are the same shape: **a thing that currently happens as a text message becoming a state the system knows about.** Build them as one pattern and Vero stops being the transport layer. The call-out is the single biggest hole in the app and it rides on dispatch, which is already designed.

## THE KIT FORM IS ALREADY DESIGNED

> **Found it — "Everneat · Request Supplies", 430px, provider-facing.** Three sections (Uniform, Cleaning Supplies, Equipment), per-item reference photo with tap-to-enlarge, size selectors XS–2XL on Top and Pants, +/− steppers, a live units tally, and "Send request to warehouse". It's good. Four deltas to ship it:
>
> **1.** It's **English only** — needs the Spanish pass.
> **2.** It uses a green accent (`#0d7a5f`), not the Pro app's black + lime — reconcile to the app tokens.
> **3.** Reference images are emoji placeholders, flagged in its own code for real warehouse catalog photos.
> **4.** It submits and forgets — the audit gap was **status**: `requested → shipped → arrived`, which is what stops the "confírmame tu dirección" thread.
>
> **One thing in it belongs elsewhere too:** the six colour-coded microfibers — dust/blue, glass/purple, scrub/gray, all-purpose/cyan, bath/light-blue, kitchen/green. That's a real Everneat system and it's currently documented only inside a request form. It belongs in the Protocol and in equipment content, where a new cleaner will actually meet it.

## EARNINGS IS CLOSER THAN IT LOOKS

> `provider-earnings.ts` already returns the chart. `buildChartData(period, …)` buckets by day in the caller's timezone, and `totalEarned` is computed as `hourlyRate × durationHours` — wages, not revenue, which is already the right basis for a W-2 crew. What's missing is small: `records[]` for the per-day hours list (the mobile types already flag it as a planned backend addition) and a provider-facing read of payouts.

## GUSTO — ALREADY BUILT

> **Not a question: it's implemented on the admin side.** `GustoOnboarding`, `GustoProviderSync`, employee sync, off-cycle and batch payrolls, payroll mode, mark-paid. So payouts are **a provider-facing read over data that already exists**, not an integration. Nobody needs to build payroll.

## ⚠️ VERIFY BEFORE EARNINGS SHIPS (flagged box, red rule)

> **Earnings currently pays booked hours, not clocked hours.** `durationHours` comes from `priceBreakdown.totalMinutes` — the quote — while the crew reports actual in and out times. If those two disagree, an Earnings screen that proudly shows "26.8 × $19.00" makes the discrepancy *more* visible, not less. Check whether approved extra time reaches `priceBreakdown`. Transparency on a wrong number is worse than no screen.

## CUT, ON THE NUMBERS

> **"Leave now" is a message chip, not a flow.** It has happened once in eleven years — that frequency doesn't justify a screen, a state or a penalty-free-completion path. A quick chip in Messages ("Something's not right here") covers it, and it's already in the prototype. Revisit only if it ever happens twice.

## Cross-reference from R2.5 that lands work IN R1

From R2.5's box **"CAN'T MAKE IT" — THE AGENT ACTS, THE HUMAN IS INFORMED**:

> This is the real urgent case, not safety. **Redispatch through the ladder immediately, then notify Vero of the change.** She reviews a decision rather than making one at 6:40 AM, and the cleaner gets "que te mejores, ya lo reasigné" instead of guilt and a phone tree. **Moves the auto-redispatch requirement into R1**, where the call-out already lives.

## Success signal for R1

From "How to tell it's working":

| SIGNAL | WHERE TO READ IT |
|---|---|
| **Call-outs arrive in the app, not by text** | After R1. Also: how much earlier coverage starts |

---

# Constraints & ship mechanics

## Two levers that decide the pace

**SHIP IN SECONDS, NOT DAYS**
> JS and asset changes go out with `eas update` — no TestFlight, no review, seconds. Only native changes need a full build. **So batch every JS-only fix into one OTA and ship weekly**, and let the native builds be rare and deliberate. **R0 and R1 are almost entirely OTA-able.**

**COPY HAS A FIXED TAX**
> Every new string costs extract → translate → compile → commit. That's cheap per batch and expensive per string, so **gather copy changes and do them together**. It also means the Spanish is written once, deliberately, instead of retrofitted screen by screen.

## R1 ship mode
- **OTA-able** (explicitly: "R0 and R1 are almost entirely OTA-able"). No native build required.
- Caveat: the phrase is "**almost** entirely" — the doc does not enumerate which R1 sliver, if any, is not OTA-able.
- Contrast: R4.5 explicitly **cannot** ride an OTA ("Either needs a config plugin and a full native build, so it can't ride an OTA").
- R1 includes a **Spanish pass** on the kit form → subject to the copy tax → batch the strings.

---

# Repos R1 targets

**R1's lane label is literally `Mobile + API / small endpoints`, and every one of its five items is tagged `GERZON + API`.** So R1 spans two repos:

1. **`everneat-pro-mobile`** (the Expo/React Native Pro app) — the "GERZON" / "Mobile" half. Evidence: `eas update`, TestFlight, native builds, MMKV, `expo-camera`, `NSMicrophoneUsageDescription`, "the Pro app's black + lime" tokens.
2. **`booking-fe`** (the backend/API) — the "API" half. Evidence:
   - The doc names **booking-fe by name**: *"`slack.service.ts` plus `messaging-settings-slack` exist in **booking-fe**, and `ai-settings.model.ts` is already there from the concierge work."* (in R2.5)
   - R3 tags two items **`WEB · BOOKING-FE`** (Coverage board; Ask queue) — confirming booking-fe is the web/admin+API repo in this plan's vocabulary.
   - R1's own named code identifiers are backend files that live in booking-fe: `provider-earnings.ts`, `buildChartData(period, …)`, `totalEarned`, `hourlyRate`, `durationHours`, `records[]`, `priceBreakdown.totalMinutes`, `GustoOnboarding`, `GustoProviderSync`.
   - Separate `BACKEND` tag is used elsewhere for backend-only items, and R3's `WHY IT'S ONE RELEASE` box says *"This is the one release that needs **both repos** moving together"* — implying the two-repo world is mobile + booking-fe.

**Gating note relevant to both repos:** *"One source of truth for design → Every screen after this one. Stitch or Figma — pick, and **point both repos at it**."*

---

# Open questions / ambiguities

1. **Which part of R1 is *not* OTA-able?** The doc says R0 and R1 are "almost entirely OTA-able" but never names the exception.
2. **Booked vs clocked hours is an unresolved blocker for the Earnings item.** "What gates what" lists *"Booked vs clocked hours resolved"* as gating *"Earnings, entirely"* — but assigns it **no release ID**. So R1's Earnings item carries an unresolved prerequisite the plan does not schedule. The action named is a verification: *"Check whether approved extra time reaches `priceBreakdown`."*
3. **No explicit acceptance criteria** are given per R1 item — only the behavioural signal "Call-outs arrive in the app, not by text" and the four kit-form deltas (which are the closest thing to a checklist).
4. **No file paths given for the mobile side** of R1 — only for the backend (`provider-earnings.ts`) and for R2 (`property-guide.model.ts`).
5. **No API endpoint names/routes** are specified for the "small endpoints" R1 is supposed to add.
6. **"the ladder"** (redispatch ladder) is referenced as if already designed/known, but not defined in this document.
7. The document is titled **"(Copy)"** — it may be a duplicate of a canonical doc; `HANDOFF.md`, `Two Chairs` and `the prototype` are named as companion reads not included here.

---

# R5 — full detail (transcribed from the artifact, 2026-09-04)

**Header:** `R5` · tag **AFTER** · lane note: **"Model + mobile / largest build"**
**Title:** *Parallel work and the room*

| # | Item (verbatim) | Owner tag |
|---|---|---|
| 1 | **Task kinds and states** — plain / dwell / cycle / blocked, with real states | BACKEND + GERZON |
| 2 | **Start now** — pre-sprays, laundry, dishwasher, the fridge rule | GERZON |
| 3 | Per-property laundry shape and fridge rule; cycle reminders; completion gate | BACKEND |
| 4 | **Room screen** — guide folded in, restock counts, per-room photos | GERZON |
| 5 | Photo auto-classification, room + before/after | BACKEND |
| 6 | Voice notes → action items, multiple per visit | BACKEND + GERZON |
| 7 | **Reduce scope** as a sibling of "more time" | GERZON + API |
| 8 | **Crew division of labour** — room-level claim on shared jobs (verify first) | GERZON + API |

## WHY LAST OF THE BUILD (verbatim)

> Biggest lift, and it depends on R2's model. It also returns time on **every single visit**, which is why it's not optional — just later. Nothing above it is blocked by it.

## Reading note (not in the source)

R5 is **not** the Protocol (that is R0.5). It is the Protocol made *executable*:
R0.5 writes the standard → R2 holds it per property (room spine) → R5 runs it per visit
(states, dwell/cycle timers, completion gate). So R0.5 is upstream of R5 in substance
even though the doc only draws the R2 dependency — "the fridge rule" cannot be a state
before someone has written down what the fridge rule is.

## Build state as of 2026-09-04 (checked against booking-fe main)

- **Item 7 "Reduce scope" has a working sibling to mirror:** `src/backend/lib/extra-time.ts`,
  `PATCH /:id/request-extra-time`, `PATCH /:id/review-extra-time` — built, tested, shipped.
- **Item 3's completion gate partly exists:** `src/backend/routes/checklist/`, plus server-side
  checklist enforcement on mobile (`dfd19d0`).
- **Genuinely zero:** task kinds/states, room screen, photo auto-classification, voice notes,
  room-level crew claim.

## Other releases — build state, same check

| Release | Built | Zero |
|---|---|---|
| R4.5 Live help | — | no LiveKit reference anywhere |
| R4.6 Company-wide video | — | nothing; rides R4.5's native build |
| R6 Feedback loop | `routes/reviews.ts` (`POST /` Customer-only, `GET /by-booking/:id`), `review.model.ts`, `onTime` logic in `dispatch.ts` + `provider-earnings.ts` | complaints-with-photos; on-time surfaced |
| R4 Getting there | Gusto admin-side complete; `time-off-request.model.ts` + routes | PTO **balance**, Gusto deep-link, commute/transit |
| R3 Availability & dispatch | `routes/dispatch.ts` `GET /candidates` (availability + time-off aware), `cover-search.service.ts`, `provider-free.service.ts` | three-state days, offers with expiry, coverage board; PR #572 is an unwired 400-line engine |
| R2.5 Ask Neatr | `ai-settings.model.ts`, `admin-agent.ts`, `customer-booking-tools.ts` | retrieval over guide/Protocol/pay; escalation |
| R0.5 | **nothing** — no Protocol document exists anywhere in either repo | all of it |
