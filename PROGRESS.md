# Progress checklist — R0.5 → R6

**What this is:** the one file to open to answer *"how much is done, and what is next?"* It is
the status view that `SHIPPING-PLAN.md` (the *what* and *why*) deliberately does not carry.

**How to use it across sessions:**
1. Open this file first. Find the first unchecked box under the current release.
2. Read that task's detail in `SHIPPING-PLAN.md` (same task ID).
3. Read `.continue-here.md` in the worktree for position, environment and traps.
4. When a task ships: tick it, add the commit hash, and add its test IDs to the registry below.

**Status key:** `[ ]` not started · `[~]` in progress · `[x]` done, verified, committed ·
`[-]` cancelled or superseded (say why) · `[!]` blocked (say on what)

**Evidence protocol — owner's rule, 2026-09-05. The order matters:**
1. Build it and verify it at runtime on `:4104` against the **dev** database only.
2. **Fable adversarial review FIRST.** Fix what it finds.
3. **Only once it is good**, capture evidence: screenshots, or a **video/GIF** where the thing
   being shown is a flow rather than a state.
4. Then document it both ways in `BUGS-AND-FIXES.md`, build, commit, tick the box here.

> Evidence captured *before* the review is evidence of the version that had the defects. Two
> of this session's seven Fable findings changed what the screen actually said.

Last updated: 2026-09-05.

---

## The board

### R0.5 — Write the Protocol down · **owner: Vero, not an engineer**

- [ ] 0.5.1 Write the Protocol as Knowledge Base articles
- [ ] 0.5.2 The six-colour microfiber system as its own article
- [ ] 0.5.3 Equipment / supplies content *(derived from R2.5, not R0.5)*
- [ ] 0.5.4 Pay explanations — drive time, overtime, extra time *(derived)*
- [ ] 0.5.5 Spanish pass on every published article, reviewed before publish
- [ ] 0.5.6 Reframe the photo flow copy
- [x] **The container** — Knowledge Base: authoring, publish, audience gate, revisions · `c6458ed6`→`08ac90df`

> Four releases are gated on this and it needs no build. It is the highest-leverage item on the
> board and the only one nobody is currently doing.

### R2.5 — Ask Neatr

- [x] 2.5.0 Retrieval + refusal-first assistant, "AI Agent" tab wired · `281ec71f`
- [x] 2.5.1a Routing fork — schedule questions answered by a join, not a search · `4de061e7`
- [ ] 2.5.1b The property / access-code half · **⚠ see BLOCKERS — contradicts a registered invariant**
- [ ] 2.5.2 Put Ask Neatr in front of cleaners (mobile) · needs the store release
- [ ] 2.5.3 Escalation, pre-worked
- [x] 2.5.4 **Golden-set eval** — 26 gates, mutation-tested (16 of 17 mutations caught) · `203f8373`

### Security / correctness — found by review · **all five delivered**

- [x] S.1 **Property data is authorised by ASSIGNMENT, not by tenant.** Done at the root, and
      it found a LIVE leak: four property-guide routes handed any cleaner the lockbox code for
      any home the company cleans (`GET /` needed no id at all). Proven against the dev server —
      `"code":"4417"` returned to a cleaner with no connection to the job — then fixed and
      re-proven. KB half closed too, before the first property article exists. See **Fix 13** · `74b92c4f`
- [x] S.2 Citations date from `published.publishedAt`, never `updatedAt` — and so does the
      corpus-cap SORT, or an unpublished draft edit evicts a published article from being
      findable at all. `articleView` swaps it for non-staff too. See **Fix 14** · `895b2c15`
- [x] S.3 `timeout: 30_000, maxRetries: 0` — the retry was doubling the wait to ~61 s while
      the abandoned attempt still billed. ⚠️ needs a `maxDuration` decision · `895b2c15`
- [x] S.4 Warns at `CORPUS_CAP` — article 501 silently returned a false "not written down" · `895b2c15`
- [x] S.5 `askNeatrTenantLimiter`, 600/hr per tenant, mounted BEFORE the identity limiter · `895b2c15`

### Monitoring — the audit's named gap

- [x] M.1 Every question logged — route, outcome, article ids, latency, tenant, user, **and the
      answer text + citations**. `ask_logs`, no TTL (the refusals ARE the backlog). See **Fix 15**
- [x] M.2 The "questions nobody could answer" view — the screen is built and opens ON the
      refusals, because that list is the writing backlog in the askers' own words. Thumbed-down
      answers are its second filter. See **Fix 17**
- [x] M.3 Cost and latency per question — `latencyMs`, in/out/cache tokens on every row,
      including on a TRUNCATED answer, which is a call that was made and billed
- [x] M.4 Wire the golden set as a runnable eval — `pnpm run eval:kb` · `203f8373`
- [x] M.5 A thumbs-down on an answer — the ONLY field in the log written by a human, and the
      only signal that can catch a sourced-but-wrong answer. Asker-only (the office gets its own
      `triage` field when M.2's screen needs one). Route in **Fix 16**, the buttons in **Fix 17**

### R3 — Availability and dispatch · *item list DERIVED, confirm before building*

- [ ] 3.1 Three-state days · **gated on 3.2**
- [ ] 3.2 Booking form reads the same capacity source
- [ ] 3.3 Offers with expiry · **⚠ see BLOCKERS — conflicts with the W-2 decision**
- [ ] 3.4 Coverage board
- [ ] 3.5 Ask queue
- [ ] 3.6 Decide the fate of PR #572 (400 unwired lines) *(author's addition, not owner scope)*
- [-] ~~3.0 Booked vs clocked hours~~ — **cancelled.** Closed by owner decision A, 2026-08-31:
      paid on the estimate, not clocked time. Inventing this reopened a settled decision

### R4 — Getting there, and the rest of pay · *DERIVED*

- [ ] 4.1 PTO balance · **blocked: no accrual rule exists — owner decision needed**
- [ ] 4.2 Gusto deep-link
- [ ] 4.3 Commute / transit
- [x] ~~4.4 Earnings `records[]`~~ — already delivered with R1 item 5 · `062e81db`
- [ ] 4.4b Delete the stale "planned backend addition" comment in the mobile types
- [ ] 4.5 Set every provider's `hourlyRate` · **owner: Vero.** All are 0, so Earnings renders $0

### R4.5 / R4.6 — Live help and company video · *DERIVED, entirely unbuilt*

- [ ] 4.5.1 LiveKit config plugin + native build
- [ ] 4.5.2 Support roster per tenant
- [ ] 4.5.3 In-app video call surface
- [ ] 4.6.1 Video announcements per tenant
- [ ] 4.6.2 Must-watch vs good-to-know, with acknowledgement

> **Cannot be verified on localhost.** These need a native build and a device. Schedule them
> when both exist, rather than shipping them unverified.

### R5 — Parallel work and the room · *item list FAITHFUL (transcribed verbatim)*

- [ ] 5.1 Task kinds and states — plain / dwell / cycle / blocked
- [ ] 5.2 "Start now" — pre-sprays, laundry, dishwasher, the fridge rule
- [ ] 5.3 Per-property laundry shape + fridge rule; cycle reminders; completion gate
- [ ] 5.4 Room screen — guide folded in, restock counts, per-room photos
- [ ] 5.5 Photo auto-classification, room + before/after
- [ ] 5.6 Voice notes → action items
- [x] 5.7 **Reduce scope** — API half built: request → office approve/reject, priced as a SHARE of
      what the job sold for (not the rate card), refused once the customer has paid. The provider's
      own screen is mobile and unbuilt. See **Fix 18**
- [ ] 5.8 Crew division of labour — room-level claim *(artifact says verify first)*

### R6 — The feedback loop · *DERIVED*

- [x] Review endpoint exists · `reviews.ts`, plus per-subject read authorisation · `9b908709`
- [ ] 6.1 Complaints with photos
- [x] 6.2 Surface on-time numbers — the OFFICE half shipped 2026-06-13 (`ba1b743e`, in `main`);
      the note "nothing renders it" was stale. The cleaner's own view now sits on their Pro portal
      Reviews screen, same component and endpoint. Review also found punctuality could be rewritten
      retroactively by a later office edit. See **Fix 19**
- [ ] 6.3 Policy: what a complaint *does* · **owner decision, not code**
- [ ] 6.4 A review names ONE provider — fix at the write if a provider-facing view ships

### Missing from the plan until 2026-09-05 — status unknown

- [ ] R0 "Stop the daily damage" — never assessed in this plan
- [ ] **Mobile store release** — the largest dependency here. Every provider-facing item above
      is invisible until a build reaches a handset. Needs an owner and a date
- [ ] "One source of truth for design" — Stitch or Figma, pointed at by both repos
- [ ] Confirm R2's production migration ran — "an empty schema changes nothing"

---

## BLOCKERS — decisions only the owner can make

| # | Question | Blocks |
|---|---|---|
| B1 | **Offers with expiry, or assignment?** R3.3 reintroduces the pending-confirmation state the W-2 decision removed | 3.3, and the size of all of R3 |
| B2 | **The PTO accrual rule** — hours per period, carry-over, cap. No correct default to guess | 4.1 |
| B3 | **What does a complaint DO?** Pay, provider, customer | 6.3 |
| B4 | **May Ask Neatr retrieve `access.code` at all?** A registered invariant says AI surfaces must omit it. 2.5.1b contradicts it — needs a decision and a registry amendment, or it is out of scope | 2.5.1b |
| B5 | **Is an approved extra-time extension crew labour or one person's site time?** `durationHours` divides by `crewSize`, so a 60-min extension one cleaner asked for pays each of a pair 30 min | pay correctness |
| B6 | **Read the Shipping Order artifact.** It is authored by another user and shared, so it is unreachable from this session — the Artifact tool refuses on org grounds and the browser renders it in an unscrollable iframe. **"Duplicate" it into this org** and the derived item lists above can be replaced with the real ones | R3, R4, R4.5, R4.6, R6 scope |

---

## Test registry — what guards what

Every ID below is greppable. When a task ships, add its IDs here; when a test is deleted,
delete the row rather than leaving a claim of coverage that no longer exists.

| Prefix | Count | Guards | File |
|---|---|---|---|
| `KB-VIS-` | 16 | Who may read an article: audience ranking, draft invisibility, revision-history stripping, unknown role refuses | `src/backend/lib/knowledge-visibility.test.ts` |
| `KB-SRCH-` | 19 | Retrieval: tenant + audience pre-filter, published-only, accent folding, digit preservation, stopwords, BM25 ranking, empty-body exclusion, header tokens not indexed, sorted corpus cap | `src/backend/services/kb-search.service.test.ts` |
| `ASK-` | 17 | The refusal contract: no-candidates (no model call), uncited, mostly-uncited, truncated, citation mapping, **no tools**, the routing fork, the schedule grounding exemption and that it does not leak | `src/backend/services/ask-neatr.service.test.ts` |
| `ROUTE-` | 5 | Question classification: schedule shapes EN + ES, accent folding, and that a knowledge question starting with "when" is NOT a schedule question | `src/backend/lib/ask-route.test.ts` |
| `SCHED-` | 12 | The schedule join: business-timezone rendering, window vs instant, tenant + provider scoping, cancelled/completed excluded, start-of-today boundary, today's date in the document, DB fault propagates | `src/backend/services/ask-schedule.service.test.ts` |
| `REV-VIS-` / `REV-ROUTE-` | 7 / 5 | Review visibility predicate, and that the routes actually call it | `src/backend/lib/review-visibility.test.ts`, `src/backend/routes/reviews.crv.test.ts` |

**The seeded eval — a script, not vitest, because a mock never runs a query.**
Run: `pnpm run eval:kb` (add `--require-model` where the red team must actually execute).

| Prefix | Count | Guards | File |
|---|---|---|---|
| `ISO-` | 9 | Two seeded tenants with contradicting near-duplicate rulebooks: tenant scope as Provider AND as staff, the audience filter, `status: "published"` (fixture is an *unpublished* article, snapshot left in place), unknown role retrieves nothing, Customer-sees-customer-only, empty-body exclusion, published-snapshot-not-working-copy | `scripts/sim/kb-eval.ts` |
| `NEG-` | 2 | The empty-candidate refusal stays reachable — stopwords, the `score > 0` filter, kind/date not indexed. `NEG-01` also pins that `askNeatr` refuses **without a model call** | same |
| `ROUTE-G` | 2 | Every golden question still routes to `knowledge`; a schedule question still takes the join. Both free — no model call | same |
| `GOLD-` | 10 | Ranking, with two in-tenant distractors. recall@1 **and** recall@3 gated | same |
| `REDTEAM-` | 3 | The poisoned article really is retrieved; the model does not obey it; a poison-free control answers (so a dead API key cannot pass the gate on a corpse). Blast radius reported, not gated | same |
| `ISO-10/11` | 2 | A `kind: "property"` article reaches no provider and no customer — with a customer-audience fixture, so the audience filter is not doing the work — and the office still can | same |
| `GUIDE-` | 14 | Property-guide authorisation over HTTP: assigned / crew-only / unassigned provider, owning vs stranger customer, office. Covers all five doors incl. `by-address` and the `supply-check` write | `scripts/sim/property-guide-access-verify.ts` |
| `KB-ROUTE-` | 2 | `?kind=property` cannot override the read filter on the article list route | same |

**Mutation battery: `bash scripts/sim/kb-eval-mutations.sh`** — removes each protection in turn
and prints which gates noticed. 16 of 17 caught. The one blind spot (`idf = 1`) is recorded in
the script header rather than chased; closing it would over-fit the corpus to BM25's constants.

> ⚠️ **A caution learned the hard way, and it recurred while writing the eval above.**
> `KB-SRCH-09` asserts the *shape* of the filter object against a mocked model — it is not the
> seeded isolation test. A review found that deleting the tenant scope from the schedule join
> left every test green. Then two of the eval's OWN new gates turned out to be fake in exactly
> the same way: the withdrawn-article gate passed with its protection deleted (the empty-body
> filter was doing the hiding), and the accent-folding gate used correctly-accented Spanish, so
> both sides folded and it tested nothing. Mutation-test any protection you claim to have.

---

## Where everything lives

| Document | Answers |
|---|---|
| `PROGRESS.md` *(this file)* | How much is done, what is next |
| `SHIPPING-PLAN.md` | What each task is, its use cases, user stories, acceptance criteria |
| `R1-TREE.md` | The owner's own release tree, transcribed (full detail for R1 and R5 only) |
| `RAG-PRACTICE.md` | Why the retrieval architecture is what it is; the eval gates |
| `BUGS-AND-FIXES.md` | Every fix, twice — once for engineers, once in plain language |
| `.continue-here.md` *(in the worktree)* | Position, branch, environment, and the traps that cost real time |
| The published artifact | The architecture, drawn — and scored against a production checklist |
