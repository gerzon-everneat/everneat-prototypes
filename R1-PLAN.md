# R1 — Verified Plan
**"The three states, the kit, and pay that works"** · verified against code 2026-08-30

Source: `R1-TREE.md` (from the *Shipping Order* artifact, 22 Aug 2026).
Verified against: `_wt-r1-api` (booking-fe @ `e0911d48`) and `_wt-r1-mobile` (everneat-pro-mobile @ `44eb269`), both off remote `main`.

---

## ⚠️ Found during review — NOT R1, ship first

**`GET /api/v1/payrolls` has no authorization.** Any authenticated account in the tenant (Provider, Customer, Intern) can read the entire tenant payroll — every provider's totals and per-booking financial data.

- `payrolls.ts:13` — `router.get("/")` has **no** role check. Its four siblings (`:161`, `:181`, `:210`, `:286`) all check `ADMIN_ROLES`. Line 11 is the *definition*, not a gate.
- `pages/api/v1/[...path].ts:599` — mounted `requireAuth` only, **no `authorizeResource`** (contrast `provider-earnings` at `:487`).
- `payrolls` is **absent from `rbac-policy.ts`**.
- `routeNeedsDb` (`:202`) is a DB-connection helper, not a security control.

Tenant scoping holds (`tenantId` from JWT) — not cross-tenant, but cross-role and cross-provider.

**Fix at the chokepoint**, not in the handler: add `payrolls` to `rbac-policy.ts` and `authorizeResource("payrolls")` to the mount, matching how `gusto` and `provider-earnings` are already done. One guard all five routes route through.

This inverts plan item V4 below: payout data is not *un*exposed pending a new endpoint — it is *over*exposed today.

---

## The goal R1 exists to serve — and what actually serves it

R1's own thesis, verbatim:

> **All three are the same shape: a thing that currently happens as a text message becoming a state the system knows about.** Build them as one pattern and **Vero stops being the transport layer.**

Vero runs the office and is today a **human message bus**: call-outs, lateness and job acceptance all arrive by text and she retypes them onward. R1 is one idea applied three times — *stop routing facts through a person*.

**Note the doc says "all THREE", not all five.** That is deliberate, and it changes how the five should be read:

| Item | Serves the thesis? | What it actually is |
|---|---|---|
| **1. Call-out → find cover** | **Yes — core** | The largest text-message hole. Doc: *"the single biggest hole in the app"* |
| **2. Running late + ETA** | **Yes — core** | A text ("running late") becomes a state with a time attached |
| **3. Assignment accepted** | **Yes — core** | Vero's *"did you get it?"* text becomes a fact the system holds |
| **4. Kit request** | ✅ **DELIVERED 2026-09-01** — `1452ec77` + `40e4cda7` + `e2522594`. **Operator catalogue (decision E):** `supply_categories` + `supply_items`, tenant-scoped, free-text categories, sizes PER ITEM, retire-never-delete, a Supplies tab in Operations, and a GENERIC starter list (never a copy of Everneat's brands) seeded through the same CRUD with no hidden base layer. **Persistence:** `POST /supplies/requests` validating every line against the tenant's own live catalogue, names denormalised so tidying the catalogue cannot rewrite history. **History:** §C's "largest known hole" — My Requests, on the request screen itself. **`arrived`:** the third state, as the CLEANER's button; the office row reads "waiting on the cleaner to confirm receipt" rather than offering to close its own loop. The `icon: LucideIcon` migration trap is closed via a stored icon NAME with a safe fallback | The seven product decisions are DEFAULTED, not answered — see below. D1 (is stock ever charged?) is the one that changes the shape |
| **5. Earnings** | **No** | Nothing here was ever a text message. It is a **trust** feature — showing a cleaner the arithmetic behind their pay. In R1 because it was *"closer than it looks"*, not because it serves the thesis |

**Four of five carry the goal; earnings is the one that does not.** The earlier "two riders" reading was wrong about the kit — it mistook *grouping* for *purpose*. The doc separates "the three states" from "the kit" in its title, but that is structure, not intent: the kit's own justification invokes the same mechanism.

Two consequences:
- **Earnings should not stand in for thesis progress.** Not an argument for dropping it — a cleaner who cannot see how their pay was reached is a real problem, and R1 was right to fix the number. It is an argument against counting it as movement on the goal, which is exactly what has happened so far.
- **Purpose and readiness are different axes.** The kit scores **high on purpose, lowest on readiness** — seven product decisions sit in front of it. That combination means it should be *unblocked* early (get the seven answered) even though it is *built* late.

### Where the work stands against the goal

| Built so far | Serves the thesis? |
|---|---|
| Crew-pay split, server + client | **No** — item 5, the rider. It answers R1's own flagged warning, so it is real R1 work, but it does not move Vero off the message bus |
| `GET /payrolls` authorization | **No** — not an R1 item at all; found while verifying |
| bson crash in payrolls | **No** — same; it also un-breaks the admin Payrolls page |
| Backend-gates rule | **No** — a standing rule, came out of the above |

**Changed 2026-08-31 — the acknowledgement backend shipped** (`b47048f7`), so one carrier is now started. Before that commit, nothing built advanced the thesis: everything was either the rider item or a defect R1 surfaced by accident. Item 3 is the first code that moves Vero off the message bus — the *"did you get it?"* text is now a fact on the booking.

Still true: **it is not finished.** The provider has no button yet, so in practice nobody can accept anything until the mobile change lands. Backend-shipped is not user-visible, and should not be counted as if it were.

### The ordering tension this exposes

The doc's **title** says *"smallest first."* The doc's **thesis** says the point is Vero. Those give different orders:

- **Smallest first** → Earnings, running late, acknowledgement, ladder, kit *(what this plan's sequence does)*
- **Goal first** → acknowledgement, running late, ladder, then the riders

The gap between them is real but small: **acknowledgement (item 3) is both nearly the smallest and squarely on-thesis**, and it is fully specified by decisions C and D with no design or product questions outstanding. It is the first piece of work that actually moves Vero off the message bus, and nothing blocks it.

---

## Verdict

R1 is **larger than the document assumes**, and the extra weight sits in one place: the doc says the call-out feature "rides on dispatch, which is already designed." **There is no dispatch code.** No auto-assign, no offer, no fallback ordering, no escalation-by-reassignment anywhere in booking-fe. That is the single biggest correction, and it is load-bearing for R1's headline item.

Against that, two items are **smaller** than the doc fears:
- **Earnings is not blocked.** The "booked vs clocked" gate the doc leaves unscheduled is narrower than stated (see V2).
- **The copy tax is one cycle**, not a project — 588 strings in catalog, Lingui, scripted.

---

## R1 status board — what is already built

Verified against `origin/main` @ `e0911d48` + `44eb269`, 2026-08-31. Markers: **DONE** · **PARTIAL** · **NONE** · **BROKEN** · **FIXED** (this session).

| R1 item | Overall | Already built | Still missing |
|---|---|---|---|
| **1. Call-out → redispatch** | ✅ **DELIVERED 2026-09-01** — `d7ced834` + `3d4f3d2f` + `501bce7d` (api), `ae122cc` (mobile). **Pre-emptive, unlike `resolve-missed`:** `PATCH /:id/call-out` runs BEFORE the job, which is the only way coverage can start earlier. `findCover()` asks who can actually work the slot via the existing `isProviderFreeAt`; `rankCoverCandidates()` orders them (coverage tier, then straight-line distance); the best is ASSIGNED. **The plan's highest-blast-radius question does not arise** — "is a candidate stamped onto providerId before they confirm?" belongs to an OFFER model, which decisions C and D already ruled out (W-2 crew: scheduled, not offered), so there is no pending-confirmation state. **Provider:** a quiet "Can't make it today?" link that reports the OUTCOME on screen rather than dismissing. **Office:** a Call-out card naming who dropped, who was assigned, why, and how many providers were checked. Two events (`cover_found` email+inapp, `cover_not_found` adds SMS). Both writes are CAS; an uncovered call-out still removes the provider | Nothing for R1. Drive-time tie-break instead of straight-line, and primary/secondary coverage tiers, both need data that does not exist yet |
| **2. Running late + ETA** | ✅ **DELIVERED 2026-09-01** — `ba3e4fca` (api) + `3981451` (mobile). **A state with an ETA:** `lateEtaAt`/`lateReportedAt`/`lateReportedBy`, `PATCH /:id/running-late`, `lateBlock()` shared predicate, 13 tests. **Customer told once:** `lateCustomerNotifiedAt` gates it — the office sees every revision, the customer is messaged only on the first. `booking.running_late` registered in the union, both v2 catalogs and an email template. **Provider:** the chip now asks *"How late will you be?"* (15/30/45) instead of sending a timeless sentence. ⚠️ Deliberately does NOT move `scheduledAt` or the arrival window — `arrivals[]` snapshots those to judge on-time, so shifting them would let a provider be scored on time against their own revised deadline. The "timeline shift" belongs in what surfaces *display* | *(superseded)* |
| ~~2. Running late (old row)~~ | ~~PARTIAL~~ — the button exists, the state does not | "Running late" chip (`on-the-way.tsx:651`), `sendHeadsUp`, 60 s undo lock. Separately: automatic lateness *nudges* already work — `booking.overdue_provider` (10 min) / `booking.overdue_office` (30 min) via `overdue-escalation.ts` | **The ETA is never asked for, sent, or stored.** No booking field, no timeline shift. The customer message is a hardcoded string, and not i18n-wrapped. The existing nudges are a timer firing *at* the provider — not a provider *declaring* a time |
| **3. Assignment accepted** | ✅ **DELIVERED 2026-08-31** — the first R1 item finished. `b47048f7` + `6770bb43` (api) and `a41d4fc` (mobile) | **Accept:** `acceptedAt`/`acceptedBy`, `PATCH /:id/accept` (CAS on the field's absence, idempotent, roster before status), `acceptBlock()` shared predicate, 10 tests. **Provider:** an unaccepted job leads with **Accept Job** instead of On My Way. **Visible:** an "Accepted — Yes · date / Not yet" row in the booking drawer, read live so a reassignment cannot leave it stale. **Escalation:** `escalateUnacceptedJobs()` tells the office about a staffed job starting within 12 h that nobody acknowledged — once per booking, telling not reassigning | ✅ **CLOSED 2026-09-01** (`38006c61`) — `departureBlock()` gates `on_the_way`, behind the default-OFF flag `require_accept_before_departure` because it is a SERVER demand only a NEW client can satisfy. Derived from `acceptBlock()` so it can only ever demand what the accept route grants: **it never blocks a departure the caller cannot unblock** |
| **4. Kit request** | **UI BUILT, BACKEND NONE** — corrected 2026-08-31 | **On `origin/feat/supply-request-preview`:** the provider-portal form (`ProSupplyRequest.tsx`, sizes enforced, steppers, live tally), the office queue (`SupplyRequests.tsx`, a real pick list — units-to-pick, line items with size/qty, mark-shipped), a typed `SUPPLY_CATALOG`, and a 187-line user-stories spec. Exactly the web-first surface decision B asked for | **Persistence** (both screens are explicitly preview-only), **`arrived`** (the UI has 2 of 3 states), **the cleaner's own request history** (the spec calls this *"the largest known hole"*), and **operator catalog management** — the 23 items are hardcoded in a frontend file, so adding one is a code change and a deploy. See step 5a |
| **5. Earnings working** | ✅ **DELIVERED 2026-09-01** — `062e81db` (api) + `6c98e85` (mobile). **records[]:** one row per completed job carrying the terms of its own arithmetic — crew-adjusted hours, the roster they were divided by, date, job, payout state. **Arithmetic shown:** the four permanently-“—” stub rows (Base Pay/Tips/Transport/Bonus — none of which this payroll has) are replaced by “6 h ÷ 2 = 3 h × $19.00” per job, summing to a Total that equals the headline because the server now derives the headline from the same list. **Payout read:** `payoutStatusOf()` + settledTotal/pendingTotal folded into the response the screen already fetches — no new endpoint, no second round-trip, no new RBAC. Resolves the manualPaymentMethod two-writer ambiguity to **pending**, never “paid”. **Two number bugs fixed:** durationHours now rounds to whole per-person MINUTES (matching `perProviderMinutes`, so an earnings row cannot sit cents off the estimate on the job it itemises), and mobile's `earnableMinutes` slot fallback no longer divides by crew (a slot is WALL time — dividing it repeated the overpayment bug mirrored). Verified by `scripts/sim/earnings-records-verify.ts` on a real MongoDB via `$documents` (reads no collection, writes nothing) | Deposit DATE, deliberately: Gusto reports that a payroll run exists, never when it lands, so “check Gusto for deposit timing” stays. A cross-period payout HISTORY would need its own route and a real payout date the data does not carry |

### Cross-cutting, found while verifying

| | Status | Note |
|---|---|---|
| `GET /payrolls` had **no authorization** | **FIXED** | Proven empirically: pre-fix Provider **200**, Customer **200** on the whole tenant payroll. Now 403/403/200, guarded at the mount |
| `payrolls` crashed for **everyone** (bson 6 vs 7) | **FIXED** | Was masking the missing guard. Also means the **admin Payrolls page was broken** and now works |
| Crew jobs **overpay** every member | **BROKEN** | Each is paid the *whole crew's* labour hours. Confirmed a bug, not a flat rate — see decision 0 |
| Earnings pays **booked**, not clocked | **BROKEN** | Per-provider `arrivals[]` + `timeLogs[]` exist and are read by nothing |
| Mobile under-reads the API | **Free win** | `earnings/types.ts:13-15` marks `scheduledCount`/`expectedTotal` "backend enhancement needed" — both already ship |
| The "dispatch ladder" | **NONE, but substrate exists** | See V1 — `occurrenceAssignment` already does *can't work → drop → surface* |
| i18n pipeline | **DONE** | Lingui, 588 strings, scripted. ~11 Spanish strings currently untranslated |

**Read in one line:** items 1, 2 and 5 have real foundations pointing slightly the wrong way; items 3 and 4 are genuinely from zero; and the two things actually *broken* today (payroll auth, crew pay) were never on R1's list.

---

## Verified corrections to the plan

| # | Doc says | Code says | Impact |
|---|---|---|---|
| V1 | "rides on dispatch, which is already designed" | **No server-side offer/accept/timeout machine exists** — that part is greenfield. **Independently corroborated by open PR #733**, whose own status table states: *"There is no provider matcher anywhere in the backend — the scheduler only ever reads `providerId`."* *But the substrate is much richer than first credited:* `recurring.service.ts` already imports `isProviderFreeAt`/`filterFreeProviders` (`:8`), asks availability with **crew-adjusted wall minutes** (`suggestCrew(labourMinutes).wallMinutes`, `:446`), and when a provider cannot work the slot **drops them and lets the visit fall to the unassigned digest**. `occurrenceAssignment` (`:130`) is a PURE rule, testable without a DB. `QuickAssignMode.tsx:217-254` auto-assigns client-side with candidate ordering. | R1 #1 is greenfield **only as a reassignment ladder**. One rung already exists — *"this person can't work it → drop → surface it"* — availability-aware and pure. R1 extends it from **drop → digest** to **drop → try next candidate → escalate to Vero**. Do not start from zero. |
| V2 | Earnings pays booked hours — gate on "booked vs clocked resolved" | Confirmed: `provider-earnings.ts:112-119` uses `priceBreakdown.totalMinutes`, never `timeLogs[]`. Approved extra time does write it (`booking.ts:4754-4768`). **~~Gap is only unapproved overrun~~ — CORRECTED IN REVIEW, see V2b.** | **Earnings is NOT unblocked.** |
| **V2b** | *(review correction)* | **Three further divergences, all structural:** (1) **Crew jobs** — `totalMinutes` is whole-crew LABOUR; the match includes secondaries (`:129`), so **each member is paid `hourlyRate × full labour hours` while clocking ~labour/crew wall hours**. (2) **Slot fallback** (`:106-112`) pays WALL time — the two branches aren't the same basis. (3) **`payrolls.ts:50-57` `totalEarned` = `amountPaid`/`computedPrice`** — *customer revenue, not wages* — grouped by scalar `providerId`, so crew secondaries vanish. | A payout read derived from payroll would **contradict the wages chart on the same screen**. Crew overpayment is a live money bug, not an R1 question. |
| V3 | Kit form "already designed — found it" | ~~Not in either repo~~ **— WRONG, corrected 2026-08-31. It exists, already built as React**, on `origin/feat/supply-request-preview`: `src/features/pro/supplies/ProSupplyRequest.tsx` (155 ln, the provider-portal form), `src/features/operations/Supplies/SupplyRequests.tsx` (193 ln, the office queue), `src/features/supplies/catalog.ts` (typed catalog incl. the microfiber swatches), plus a 187-line spec at `docs/booking-fe/features/supply-requests-user-stories.md`. Both screens self-label `// ponytail: preview only — no API call, no persistence`. | **The doc was right and I was wrong.** My search looked for the *design* (430px HTML, green `#0d7a5f`) — it had already been translated into React with app tokens on a branch I never checked, so it matched nothing I grepped for. Item 4 is **further along than any other R1 item**, and already on the surface owner decision B asked for. |
| V4 | Payouts = "a provider-facing read over existing data" | Data exists; **surface does not**. `rbac-policy.ts:17` gates `gusto` to Owner/Admin; `payrolls.ts:11` hard-gates all 4 routes. Provider gets 403. | Needs a **new provider-scoped endpoint**. Nothing to simply expose. |
| V5 | Running late = a state with an ETA | It is a **hardcoded chat string** — `on-the-way.tsx:200` `"Heads-up from your cleaner: running a little late."` + 60s Undo. No ETA captured, no booking field, no timeline shift. Also **not i18n-wrapped** (Spanish users send English to customers). | Further from a state than the doc implies. |
| V6 | Assignment accepted — build it | **Zero scaffolding.** No `acceptedAt`, no accept/decline transition, no event key. State machine has no Provider-initiated entry into `assigned`. | Only item with literally nothing to build on. |
| V7 | Call-out — build it | **More than credited**: `missedResolution` + `PATCH /:id/resolve-missed` (write-once CAS) + `PATCH /:id/review-resolution` + admin notification. | But it is **post-hoc** and approval → `cancelled`, i.e. the opposite of redispatch. |

**Free win found:** mobile `earnings/types.ts:13-15` marks `scheduledCount`/`expectedTotal` as "backend enhancement needed" and optional — the backend **already returns both** (`provider-earnings.ts:194-195`). Mobile is under-reading shipped data.

---

## How #1 and #3 relate — they are TWO things, not one

*(Corrected 2026-08-31. An earlier draft of this plan merged them into a single "offer queue with accept/decline/timeout". That was wrong, and expensive — see below.)*

The doc gives item 3 exactly one line — *"Assignment accepted — visible, with escalation when it isn't"* — and never says whether it covers **every** assignment or only auto-dispatch after a call-out. Two readings, very different costs. **The evidence favours the cheap one.**

**The deciding detail: this is a W-2 crew.** The doc says so itself, in the earnings section — *"wages, not revenue, which is already the right basis for a W-2 crew."* Employees are **scheduled**, not **offered** work they may decline. An accept/decline queue is a gig-economy shape and would be the wrong shape for this business. Letting providers decline is a **labour-model decision**, and it must not arrive as a side effect of a feature.

So:

| | **#3 — Acknowledgement** | **#1 — Reassignment (the ladder)** |
|---|---|---|
| Applies to | **Every** assignment the office makes | Only when someone calls out |
| Who decides | Vero, exactly as today | The system finds cover, Vero reviews |
| Provider can decline? | **No** — they acknowledge, they don't choose | n/a — they are already out |
| Shape | A field, a button, a timer | Ordered candidate walk + escalation |
| Cost | Modest | The big one |
| Needed for the other? | No | No |

**The only shared piece** is *"nobody responded within N minutes → escalate."* That is small. Write it once, use it in both — but do **not** let it fuse the two features into one machine.

**Why the earlier merge was costly:** an offer queue changes *who decides* assignments, and it drags in the five-consumer blast radius below (auto-complete closing an unaccepted job, `expectedTotal` inflation, chat-participant invariant, unassigned-digest nagging). Acknowledgement touches none of that, because the booking is genuinely assigned the whole time.

**Ask Vero before building either.** Does she want to *see* that a cleaner has read the job, or does she want the system to *move on without her* when they haven't? Those are different products, and her answer settles item 3's scope.

**#2 (running late)** is a small independent state. **#4 (kit)** is independent greenfield. **#5 (earnings)** is independent and small.

---

## In R1, missing from this plan until now

*Added 2026-08-31 after reading the source artifact directly rather than a transcription. Three things R1 states that this plan had dropped.*

### 1. "Leave now" is CUT — do not build it

R1 cuts it explicitly, with the reasoning and the replacement both named:

> **"Leave now" is a message chip, not a flow.** It has happened once in eleven years — that frequency doesn't justify a screen, a state or a penalty-free-completion path. A quick chip in Messages ("Something's not right here") covers it, and it's already in the prototype. **Revisit only if it ever happens twice.**

This plan carried no record of the exclusion, which is how a cut feature quietly gets built anyway. It is **out of scope by decision, not by oversight** — and the bar for reopening it is stated: it happens a second time.

### 2. The success signal — how you know R1 worked

R1 has a stated measure, and the plan had no definition of done at all:

> **Call-outs arrive in the app, not by text** — after R1. Also: **how much earlier coverage starts.**

Two things follow. The primary measure is **behavioural, not functional** — not "the endpoint exists" but "Vero stopped receiving texts", which can only be read after real use. And the second half, *how much earlier coverage starts*, is the actual business case for the ladder: the point isn't logging a call-out, it's the hours of notice gained. **Neither is measurable unless the call-out path records when the call-out arrived and when cover was found** — a data requirement that falls out of the success signal, not the feature description.

### 3. Ownership

Every one of R1's five items is tagged **`GERZON + API`** — the same person on both halves, mobile and backend. No item is backend-only or mobile-only, which is worth knowing before planning parallel work: the five items cannot be split across people along a repo boundary, because none of them respects one.

---

## Sequence — smallest first, matching the doc's own title

**1. Earnings (#5) — ✅ DONE 2026-09-01 (`062e81db` / `6c98e85`). Original plan below, kept for the reasoning.**
- Add `records[]` to `provider-earnings.ts` (shape already written at mobile `types.ts:36-43`).
- Uncomment mobile `records`; **delete the stale "enhancement needed" comment** and make `scheduledCount`/`expectedTotal` non-optional.
- **Close the `GET /payrolls` hole first** (top of this doc). It is in this step's blast radius and is a live leak.
- Provider-scoped payout read: a **route on the existing `provider-earnings` router** (its RBAC resource already admits Provider, `rbac-policy.ts:13`) — not a new resource. Smaller than first estimated.
- ⚠️ **Do NOT derive it from `payrolls.ts`** — that number is customer *revenue*, grouped by scalar `providerId`. It would contradict the wages chart beside it and drop crew secondaries.
- Today the screen punts: *"PAID VIA GUSTO · Check Gusto for deposit timing"*, chart empty, breakdown all `—`.
- ⚠️ **Ship the arithmetic disclosure only after the crew-hours question (V2b) is settled.** Showing "26.8 × $19.00" on a crew job currently displays each member the *whole crew's* labour hours. Transparency on a wrong number is worse than no screen — the doc's own warning, and it bites harder than it knew.

**2. Running late (#2) — small, self-contained.**
- Capture an ETA; persist on the booking; shift the timeline; notify customer **once**.
- ⚠️ **Shifting the timeline launders the on-time stat.** `/ontime` snapshots baselines at arrival from the then-live schedule (`provider-earnings.ts:219-222, 288-292`) — a provider who declares late and shifts the window before arriving scores structurally 100% on-time, and moves the overdue-escalation deadline too. Snapshot the ORIGINAL schedule.
- ⚠️ Timeline shifts must go through the business-timezone machinery (`scheduledAt` is a true UTC instant of business wall time).
- ❌ **Do NOT wrap the `HEADS_UP` bodies (`on-the-way.tsx:201,208,215`) in Lingui.** They are CUSTOMER-facing chat bodies — Lingui would render them in the *provider's* locale, so a Spanish-speaking cleaner sends Spanish to an English-speaking customer. The file already imports Lingui heavily, so the raw literals look deliberate. Localising these needs the *recipient's* locale, and is an owner decision — not a drive-by fix.

**3. Acknowledgement (#3) — modest, and safe.**
- Gate on Vero's answer first (see the split above): *see that they read it*, or *move on without her*? Build only the former unless she says otherwise.
- `acknowledgedAt` + `acknowledgedBy` on the booking. **No new booking status, and no change to who assigns.** The booking is genuinely assigned throughout, so none of the blast radius below applies.
- Provider-side: a button on the job. Office-side: a tick or a silence in the list.
- Escalation on silence — reuse the tiered shape `overdue-escalation.ts` already proves (nudge provider, then tell the office on a *later* tick).
- New event keys go in **both** notification catalogs — they are sync-guarded by a governance test.
- ❌ **No accept/decline.** These are W-2 employees. Adding a decline path is a labour-model change and needs the owner to say so explicitly.

**4. The ladder (#1) — the real work.**
- Ordered candidate resolution when someone calls out. Build on **`provider-free.service.ts`** (`isProviderFreeAt`/`filterFreeProviders`); ask availability with **crew-adjusted wall minutes**, never raw labour; use `assignedProviderIds()`/`providerConflictFilter()` so crew jobs don't double-book.
- Extend the rung that already exists: `occurrenceAssignment` currently does *can't work → drop → unassigned digest*. R1 makes it *drop → try next candidate → escalate to Vero*. She reviews a decision instead of making one at 6:40 AM.
- Existing `missedResolution` (V7) stays as the post-hoc path. *Correction:* its approval is not always `cancelled` — `approve_worked → completed`, only `approve_no_show → cancelled` (`booking.ts:4591-4592`).
- ⚠️ **Blast radius — only if a candidate is stamped onto `providerId` before they confirm.** Then: `providerConflictFilter` blocks that provider's real availability; the **auto-complete sweep can close a job nobody took** (it sweeps `confirmed` + provider); `EXPECTED_STATUSES` inflates `expectedTotal` on the Earnings screen from step 1; and chat sync breaks the feature-effects invariant *"provider is in the booking chat IFF they are the current providerId"*. If nothing is stamped, the unassigned digest nags the office mid-search. **Decide this explicitly — it is the core design question of the ladder.** Acknowledgement (#3) sidesteps it entirely, which is the other reason to keep them apart.
- ⚠️ Bookings created already-assigned sit in `confirmed` WITH a `providerId` (`booking.ts:460-463`) — two "provider attached" states already exist.
- ⚠️ Recurring series generate visits already-crewed via `series-roster.ts`. Decide whether a generated visit that loses its cleaner enters the ladder.
- **Order-of-work:** land PR #733 first so the roster surface is consistent before the ladder writes to it.

**5. Kit request (#4) — the UI exists; the backend and the catalog do not.**

*Rewritten 2026-08-31 — the earlier version of this step assumed the design was missing. It is not; see V3.*

**5a. Operator catalog management — NEW, and it comes first.**

> **This is a white-label product, so the operator owns their own kit list.** That makes 5a a **blocker, not a refinement**: the 23 hardcoded items are *Everneat's* uniform and *Everneat's* brands. Ship as-is and a second tenant is ordering somebody else's kit. The feature cannot go to a second business without this.

Today the list of orderable items is **hardcoded in frontend code**: `src/features/supplies/catalog.ts`, 23 items across 3 categories, shipped in the JS bundle and read by BOTH the cleaner's form and the office view. Its own comment states the intent — *"hardcoded preview catalog. When this feature is real, it becomes a tenant-scoped `supply_catalog` collection and this file is deleted."* **Adding one item currently requires a code change and a deploy.** There is no operator screen: the "Catalog" panel in the office view is read-only (those are colour swatches, not checkboxes).

It also has to land **before** persistence — every stored request line references an item id, so the catalog is the thing request rows point at. Wire the request backend to a hardcoded array and the migration happens later, under live data.

**Copy the pattern already in the product, do not invent one.** Operations already hosts several tenant-scoped, operator-managed catalogues with exactly this shape — `ExtrasRules.tsx`, `CategoriesRules.tsx`, `SpacesRules.tsx` under `src/features/operations/Rules/content/`. **Extras is the closest analog**: a list of tenant-defined items with per-item settings behind a drawer (the recent quantity-config work is the same shape as per-item sizes). Supplies should be another tab in that family — same CRUD, same drawer, same tenant scoping — not a new top-level section with its own conventions.

Scope:
- `supply_catalog` collection, **tenant-scoped** like every other collection. Categories are per-tenant and named by the tenant (story A1: *"Categories are whatever that business named them, not a fixed set"* — today all three are hardcoded).
- Operations CRUD: add / edit / reorder / retire an item. **Retire, not delete** — historical request lines must still resolve an item that is no longer orderable.
- **Sizes are per item per business** (story B4) — a vest sized S–3XL and a boot cover sized 8–13 must coexist. Today `UNIFORM_SIZES` is one global array applied to Top and Pants.
- Keep the colour-swatch affordance: the six colour-coded microfibers are a real operational system (bath cloth never touches a kitchen counter), so an item is *either* icon-or-image *or* a colour swatch.
- ⚠️ **Migration trap:** each item currently carries `icon: LucideIcon` — a **React component reference**, which cannot be stored in Mongo. The collection stores an icon *name* mapped to a component in the frontend, or the field is replaced by an uploaded image. Decide before designing the "add an item" form, because it changes what that form asks for.
- Gated by **D7** (below).

**One question white-label raises that the spec does not ask: what does a brand-new tenant start with?** Three options, and it is an onboarding decision, not an engineering one:
1. **Empty** — honest, but the operator faces a blank screen and 23 items of typing before a cleaner can order anything.
2. **A starter catalogue they can edit** — generic categories (Uniform / Cleaning Supplies / Equipment) with common items, everything renameable and removable. Fastest to a working feature.
3. **Copy Everneat's** — wrong. It carries one business's brands and colour conventions into everyone else's account.

Option 2 is the usual answer, with one caveat worth stating: **a seeded item is still the tenant's to delete**, so seeding must go through the same CRUD as a hand-added one — never a hidden read-only base layer, or "retire" and "edit" behave differently on seeded vs added items for no reason the operator can see.

**The colour-coded microfibers are Everneat's system, not a platform feature.** Blue/purple/gray/cyan/light-blue/green keeps a bath cloth off a kitchen counter — a genuinely good convention, but *theirs*. In a white-label catalogue the platform supplies the **swatch capability**; each tenant chooses their own colours and meanings.

**5b. Persistence for the request flow.**
- `POST /supply-requests` + the office queue's reads. Nearest existing thing, `POST /by-guide/:guideId/restock`, is **only a timestamp flag** — not reusable, and must NOT be merged with it (different collection, per "The Web Counterparts").
- Status: `requested → shipped → arrived`. The UI already has **two** of three (`Pending` → `Shipped`, with a Mark-shipped action); **`arrived` is missing**, and it is the state that ends the "did it turn up?" thread (story C6, the cleaner confirming receipt).
- **§C of the spec — the cleaner's own request history — does not exist at all.** The spec calls it *"the largest known hole"*: the preview submits and forgets. A cleaner cannot see what they asked for or what state it is in.

**5c. Finishing the UI.**
- Real catalogue photography with tap-to-enlarge — still icons, i.e. still placeholders.
- Fix the sticky submit bar, which currently overlays the last rows of the list.
- Spanish pass (~40–60 strings, one extract/translate/compile cycle).
- The six colour-coded microfibers also belong in Protocol/equipment content, not only inside a request form.

**Blocked on the spec's seven decisions** (`docs/booking-fe/features/supply-requests-user-stories.md`) — product calls, not engineering. The two that change the shape most: **D1** (does stock cost the cleaner anything — if ever yes, this becomes a money feature with receipts and disputes) and **D7** (who may change the catalog).

---

## Owner decisions — ANSWERED 2026-08-31

| # | Question | Answer |
|---|---|---|
| **A** | What is a crew member paid? | **Their own share of the ESTIMATE.** 6 h estimated duration, 2 providers → **3 h each — even if the job actually took 2 h.** Pay follows the quote, divided by the roster. |
| **B** | Kit request | **It is a NEW feature, not a port.** Build it in the **provider portal (web) FIRST** so the API is easy to test, then the mobile app. |
| **C** | Assignment accepted | **A confirmation notification in the platform** — *"[provider name] accepted [booking identifier]"*, identified the way a booking already is (owner · property · apartment no.). Nothing more. |
| **D** | How long does acceptance wait? | **Until accepted.** It is an **additional stage before "On my way"** — a provider cannot set off until they have accepted. |
| **E** | Does the kit stay in R1, given how much larger it turned out to be? | **Yes — it stays, and operator catalogue management is inside R1's scope.** Not a follow-up release. Each business defines the kit its own cleaners can request; that IS the feature in a white-label product, not an extension of it. |

### On E — why "port it" understated the work, and why it still stays

R1's line reads *"Kit request — the form exists; port it, translate it, add status."* That sentence was true **from Everneat's own vantage point**: for one business with one kit, porting a built form really is most of the job. White-label changes the subject without changing the sentence — twenty businesses need twenty kit lists, so "the form exists" stops being the whole story and the catalogue behind it becomes the feature.

So the item is not mis-scoped, it is **under-described**. It stays in R1 as written, sized honestly: catalogue CRUD + request persistence + history + the `arrived` state. Two consequences to hold onto:
- **The kit is NOT OTA-able**, unlike the rest of R1. Decision B puts it in the provider portal (web) first, which is booking-fe — a normal deploy — and the catalogue screen is an Operations admin surface. R1's *"almost entirely OTA-able"* covers the other four items, not this one.
- **It is the one R1 item gated on product decisions rather than engineering.** The other four can start now; this one moves at the speed of the seven answers below.

### What A settles beyond itself

**Pay stays on the quote — the clocked-hours question is closed, not deferred.** "Even if the job was done in 2 h" is explicit: actual worked time does not change pay. So:
- The **booked-vs-clocked divergence is now a policy, not a bug.** `timeLogs[]`/`arrivals[]` stay unread by earnings, correctly.
- **Unapproved overrun is not paid.** That follows directly, and closes the old decision 1.
- **The Earnings arithmetic display is unblocked** once the division ships — "3 h × $19.00" becomes a number the business will stand behind, which was the only reason to withhold it.
- The **slot fallback needs no change**: `scheduledEndAt − scheduledAt` is already per-person wall time. Dividing the labour branch makes both branches agree in basis for the first time.

### What D settles beyond itself

`assigned → accepted → on_the_way` is a **real new stage in the booking lifecycle**, not just a flag. It is a gate: no acceptance, no departure. And because it **waits indefinitely** rather than timing out, R1 needs **no escalation timer and no candidate ordering for acceptance** — the office simply sees an unaccepted job. That removes the whole escalation-clock question from item 3.

### Still genuinely open

**Candidate ordering for the CALL-OUT ladder (item 1) — now HALF answered.** The "Coverage-Aware Dispatch" design supplies the ranking (availability → coverage tier → drive time). What it does not supply is the **automation**: it ranks candidates *for a human*, with no offer, timeout or escalation. So item 1 still needs one decision — **does the system assign the top-ranked candidate itself, or does it just show Vero a ranked list and let her pick?** The doc's own line, *"she reviews a decision rather than making one at 6:40 AM"*, argues for the former; the dispatch design assumes the latter.

**The kit's seven product decisions** (in `docs/booking-fe/features/supply-requests-user-stories.md`) — the preview cannot be wired to a backend until they are settled. They are product calls, not engineering ones:

| # | Question | Why it changes the build |
|---|---|---|
| **D1** | ~~Does stock cost the cleaner anything?~~ | ✅ **ANSWERED 2026-09-01: FREE, and stays free.** No money fields exist in `supply-request.model.ts` and their absence is now load-bearing rather than unfinished — adding one reopens a settled decision. This closes the highest-consequence of the seven: charging would have made the kit a money feature (receipts, disputes, tax treatment) that no retrofit makes cheap |
| **D2** | May every cleaner order, or only leads/supervisors? | Today any provider login can order anything |
| **D3** | Is there an approval step above some threshold? | Nothing stops a request for 500 units |
| **D4** | Ship to the cleaner, or collect at the office? | Decides whether an address is even needed |
| **D5** | May a cleaner cancel or edit after sending? | The preview has no path back |
| **D6** | A cleaner working for two businesses — separate catalogs and histories, or merged? | Multi-tenant providers exist today |
| **D7** | **Who may change the catalog — Owner only, or Admin too?** | **Gates operator catalog management (step 5a) entirely** |

---

## Superseded — original open questions

0. **Crew hours — ANSWERED 2026-08-31: it is an overpayment bug.** On a crew job each member is paid `hourlyRate × the WHOLE crew's labour hours` (3 cleaners on a 6 h labour job → 18 h paid against 6 h sold; adding a crew member multiplies the wage bill while revenue stays flat).
   **The rest of the codebase already knows the right shape** — availability asks with `suggestCrew(labourMinutes).wallMinutes` (`recurring.service.ts:446`), and `feat/chip-block-span` teaches the calendar the same. **Earnings is the only consumer still reading raw labour.** That is strong evidence of oversight, not a deliberate flat rate.
   ⚠️ **Do NOT drop `suggestCrew()` straight into earnings** — it derives a *suggested* crew size from the labour figure. Pay must divide by the **actual** roster (`assignedProviderIds().length`), snapshotted at completion, or a job dispatched with 2 people pays as though 3 turned up.
   Still to decide: divide-by-roster (stopgap, keeps cost predictable, still pays the quote) vs. pay the clock from per-provider `arrivals[]` + `timeLogs[]` (correct, subsumes the unapproved-overrun question, makes labour cost variable).
1. **Unapproved overrun** — does the business pay clocked time beyond an unapproved quote? (Smaller than #0.)
2. **Where is the kit form?** Not in repos or artifacts. Another chat, a Figma file, or rebuild from the description?
3. **Item 3's scope — ask Vero.** Does she want to *see* that a cleaner has read the job (acknowledgement, cheap), or does she want the system to *move on without her* when they haven't (dispatch, expensive)? The doc's one line supports the former; the W-2 crew detail supports it harder. **Nobody should build item 3 until she answers.**
4. **May a provider DECLINE an assignment?** Default answer: **no** — they are W-2 employees, they acknowledge. Say yes only deliberately; it changes the labour model, not just the app.
5. **Ladder ordering rule** — by what? Availability, rating, proximity, seniority, round-robin? The doc never says, and it is the core of the ladder.
6. **Escalation timeout** — how long before the ladder tries the next candidate, and how long before silence on an acknowledgement escalates? Two different clocks, both unspecified.
7. **Does the ladder stamp `providerId` before the next cleaner confirms?** The single highest-blast-radius choice in R1 — see step 4.
5. **R0 is unmerged** (`fix/r0-daily-damage`, 3 commits, not in `origin/main`). Does R1 stack on R0 or land independently?

---

## Design &amp; prototype inventory (swept 2026-08-31)

Material already exists for **four of the five items**. This section corrects an earlier draft that reported almost none of it.

| Item | Design / prototype | Where |
|---|---|---|
| **1. Call-out ladder** | **Ordering rule designed, with a working prototype** — but for *manual* dispatch, not auto-redispatch | Artifact **"Coverage-Aware Dispatch"** (design only, no code) |
| **2. Running late** | **No design for the ETA.** Only an "I'm running late" chip in `public/prototypes/provider-prototype.html`, matching today's hardcoded string. *But the hard half is built:* `routes/drive-times.ts` serves server-side ETA and the on-the-way screen already consumes it | repo prototypes |
| **3. Acceptance** | **Nothing.** No prototype anywhere. The only specification is owner decisions C and D | — |
| **4. Kit request** | **Built React preview**, both sides (provider + office), plus a 187-line spec | `origin/feat/supply-request-preview` |
| **5. Earnings** | **Chart + payouts designed** — `v4/pro-mobile.html` screen 6 has the gross hero, weekly bar chart, **Next payout** card and **payout history** rows. Mobile also has `04-earnings-messaging-notifications/04-UI-SPEC.md`. **The arithmetic disclosure has no design at all** | repo prototypes + mobile `.planning/` |

### The ordering rule, from "Coverage-Aware Dispatch"

> **Available &amp; primary → available &amp; secondary → available with no coverage set → unavailable → outside coverage.** Tie-break on **drive time** ascending.

Availability dominates, then coverage tier, then travel. No rating, no seniority, no round-robin. Each row explains itself in one line (*"Primary area · free 9–2 · 11 min from previous job"*).

**Read the scope carefully — it is not the ladder.** That design **ranks candidates for a human dispatcher**; it contains no offer, accept, decline, timeout or escalation, and says the dispatcher's action is unchanged. Out-of-coverage providers are **ranked last behind a divider, never hidden**, and assigning one records the override. So it gives item 1 its *ordering function* but not its *automation*. It is design-only and unimplemented.

It also surfaces a live bug worth knowing independently of R1: the coverage predicate is **three lines duplicated in five places**, and `if (!locs || locs.length === 0) return true` means **an unconfigured provider matches every ZIP in the country**, while a configured one is invisible one ZIP outside their list. `ReassignBookingModal` meanwhile filters by nothing at all — so no coverage check runs when a dispatcher actually assigns.

---

## Overlap with open PRs (checked 2026-08-31)

Neither fixes anything R1 needs — **no branch anywhere modifies `provider-earnings.ts`, `routes/payrolls.ts`, or adds a `payrolls` RBAC entry** — but both touch R1's ground:

- **#733 `fix/edit-wizard-series-provider`** — completes assignment *propagation* (a chosen cleaner reaching the series and its future visits) from the Edit wizard, which was silently a no-op. R1 needs assignment *replacement* (call-out → try next candidate → escalate). Same area, layer above. **Land #733 first** — the ladder should write to a roster surface that is already consistent across all three entry points, not race it. Its body is also the independent confirmation for V1.
- **#734 `worktree-fix-stale-payment-intent-archive`** — reconciles stale Stripe intents; touches `scheduler.ts`. R1's offer **timeout** will almost certainly also live in `scheduler.ts`, so expect conflict surface there. Unrelated in behaviour.

Also nearby: `feat/crew-aware-availability` (availability counts crews) and `feat/chip-block-span` (calendar block from labour + current crew). Both teach the codebase labour÷crew — see decision 0.

---

## Ship mechanics

- **OTA-able** per the doc — no native build. **But** `eas update` is never run without explicit say-so in that session (standing rule; OTA was once pushed without consent). Default path stays commit → PR → store build.
- Copy changes batch into one extract/translate/compile cycle; commit `.po` + `.js` **with** the screen.
- Owner merges to `main`. Branches: `feat/r1-api`, `feat/r1-mobile`.
