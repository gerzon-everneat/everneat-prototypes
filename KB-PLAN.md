# KB-PLAN — Knowledge Base and the rest of the Shipping Order

**Status:** DRAFT as of 2026-09-04. Sections marked ⏳ are awaiting the RAG research
(`RAG-PRACTICE.md`) and the Fable adversarial critique; everything else is settled.

**Source of truth for scope:** `R1-TREE.md` (verbatim transcription of the Shipping Order
artifact, R0→R6, plus the verified build-state table).

**Working branch:** `worktree-knowledge-base` in
`booking-fe/.claude/worktrees/knowledge-base`, based on `origin/main` @ `c34d16da`.
**Test server:** `http://localhost:4104`, `MONGODB_DB_NAME=dev`. Never prod.

---

## 1. Why the tree is being re-cut

The artifact's own ordering (R0 → R6) was written on 22 Aug 2026 against an assumed build
state. Checking the code on 2026-09-04 found that assumption wrong in three places, and each
one moves a release:

| Assumption in the artifact | Reality | Effect on order |
|---|---|---|
| R6 is a full release ("Review endpoint" gates the rating stat, complaints, and coaching *entirely*) | `routes/reviews.ts` already exists — `POST /` (Customer-only, completed bookings) and `GET /by-booking/:id`, plus `review.model.ts`. `onTime` logic exists in `dispatch.ts` and `provider-earnings.ts` | **R6 moves much earlier.** It is a finishing job, not a build, and it is the last real blocker on the parked coaching agent |
| R5 is uniformly the largest greenfield build | "Reduce scope" is explicitly *"a sibling of 'more time'"* — and `lib/extra-time.ts` + `PATCH /:id/request-extra-time` + `/review-extra-time` are shipped and tested. A completion gate partly exists in `routes/checklist/` | R5 stays late, but **opens with a cheap item** instead of a model rewrite |
| R0.5 is "just words" — a copy task | It is unwritten *and* it has no home. There is no surface in the product that owns the Protocol | **R0.5 becomes a feature**, not a document: the Knowledge Base |

Plus the owner's new requirement: **a Knowledge Base must appear in the admin menu.** That is
what turns R0.5 from a Google Doc into a product surface, and it is also the corpus R2.5's
agent retrieves from. So it sits at the front of everything downstream of content.

---

## 2. The delivery tree

IDs are mine (`D`) so the sequence is unambiguous; the artifact's `R` numbers are kept beside
them so nothing loses its provenance.

| ID | Name | Covers | Depends on | Ship mode |
|---|---|---|---|---|
| **D0** | Land what is already built | finishes R1, R2 | — | merge + migration + OTA |
| **D1** | **Knowledge Base** | absorbs **R0.5**, extends R2 | D0 (R2's model must be live) | web (admin) + API |
| **D2** | Ask Neatr | **R2.5** | D1 (needs a corpus) | API + mobile, OTA |
| **D3** | The feedback loop | **R6** | — (independent; can run beside D1) | API + mobile, OTA |
| **D4** | Pay and getting there | **R4** | — | API + mobile, OTA |
| **D5** | Availability and dispatch | **R3** | PR #572 finished and wired | cross-repo |
| **D6** | Parallel work and the room | **R5** | D1 (room content) + R2's model | model + mobile, largest |
| **D7** | Live help and announcements | **R4.5 + R4.6** | one native build | **native build, no OTA** |
| **D8** | The coaching agent | the parked item | **D1 + D3** | API |

**What changed versus the artifact's order:** R6 (→D3) moves from last to third, because its
endpoint exists. R0.5 is promoted into a real release (D1) because it acquired a surface.
Everything else keeps the artifact's relative order and its stated gates.

**Two levers from the artifact that constrain all of this, unchanged:**
- *Ship in seconds, not days* — JS/asset changes go out with `eas update`. Only D7 needs a
  native build. So batch every JS-only fix into one OTA and ship weekly.
- *Copy has a fixed tax* — every new string costs extract → translate → compile → commit.
  Gather D1's Protocol strings, D2's agent copy and D4's PTO strings into **one** Spanish pass.

---

## 3. Personas

| Who | Role | What they actually do today |
|---|---|---|
| **Vero** | Office / dispatch | The human message bus. Call-outs, lateness, instructions and Docs links all reach her by text and she retypes them onward |
| **Marilú** | Cleaner (provider), reads Spanish | Works from texts and Google Docs links. Asks the office the same questions repeatedly |
| **The owner** | Tenant admin | Owns the standard of work but has nowhere to write it down |
| **The customer** | Books the clean | Currently learns nothing about what "done" means |

---

## 4. D1 — Knowledge Base: use cases and user stories

### Use cases

**UC-1 — The owner writes the Protocol once.**
The owner opens Knowledge Base in the admin menu, creates the Protocol, and writes the standard
of work: the six colour-coded microfibers (dust/blue, glass/purple, scrub/gray, all-purpose/cyan,
bath/light-blue, kitchen/green), pre-sprays, dwell times, the fridge rule. It is published
once and every cleaner sees the same version.

**UC-2 — A new cleaner meets the system on day one.**
Marilú opens the app, finds the Protocol in Spanish, and learns the microfiber system *before*
she is standing in a bathroom holding the wrong cloth. Today that system is documented only
inside a supply-request form, which she will not see until she needs supplies.

**UC-3 — Vero stops sending Docs links.**
Property-specific instructions (access, lockbox, laundry shape, fridge rule, room notes) live
against the property in the Knowledge Base rather than in a Google Doc pasted into a text.
The artifact's own success signal: *"Vero stops sending Docs links — count them weekly; the
number should go to zero."*

**UC-4 — Equipment content has a home.**
Supplies and equipment get descriptions and reference photos that the kit request form links
to, instead of the form being the only place the information exists.

**UC-5 — The corpus is ready to be asked questions.**
Every article carries the structure D2's retrieval needs (tenant, scope, language, an explicit
"this is the answer" body) so Ask Neatr is a retrieval layer over real content rather than a
content project wearing an agent costume.

### User stories

| ID | As a… | I want… | So that… | Acceptance |
|---|---|---|---|---|
| KB-01 | owner | a Knowledge Base entry in the admin menu | the standard of work has one home | Menu item renders for Owner/Admin, routes to a list, hidden from Customer/Provider roles |
| KB-02 | owner | to write and publish an article | cleaners read one version, not a forwarded screenshot | Create → edit → publish; drafts are invisible to providers |
| KB-03 | owner | articles scoped per tenant | my standard is mine | A tenant can never read another tenant's article — enforced in the query, not the UI |
| KB-04 | owner | to write in English and have Spanish available | the crew reads its own language | Both language bodies stored on one article; one Spanish pass, not per-screen retrofit |
| KB-05 | owner | to attach an article to a property | property-specific instruction stops being a Docs link | An article can be scoped to a property and shows on that job |
| KB-06 | cleaner | to read the Protocol in the app in Spanish | I know what "good" is without asking | Provider-visible list + detail, Spanish default from the existing language selection |
| KB-07 | cleaner | to find the microfiber system where I'd look for it | I use the right cloth | Equipment content reachable from both the Protocol and the kit form |
| KB-08 | office | to see which articles exist and when they changed | I can trust it is current | List shows status + last edited |

⏳ **Open design decisions — locked before any code is written** (these are exactly what the
Fable review was asked to pressure-test, and getting one wrong is expensive to undo):
1. What is the unit of content — an article, or a structured record per kind (protocol /
   equipment / property note)?
2. How does it relate to the **existing** `property-guide.model.ts` and `checklist`
   collections? A second overlapping store is the failure mode to avoid.
3. Per-tenant only, or is there platform-level content every tenant inherits?
4. Does it version, and is publish/draft a state or a separate revision?
5. Spanish: translate-on-write (stored) or translate-on-read (generated)? The repo's copy-tax
   rule pushes toward stored, but the RAG research may argue otherwise for retrieval.

---

## 5. D2 — Ask Neatr: use cases and user stories

### Use cases

**UC-6 — A question that has an answer.** Marilú asks *"¿qué trapo uso para el baño?"* and gets
the Protocol's answer, in Spanish, with a citation back to the article.

**UC-7 — A property-specific question.** *"¿dónde está la llave?"* on a job resolves against
that property's guide — and never another property's.

**UC-8 — A question with no answer.** The agent says it does not know and offers to ask the
office, rather than inventing a lockbox code. For a corpus containing access codes and
definitions of "done", a confident wrong answer is worse than a refusal.

**UC-9 — Escalation arrives pre-worked.** When it does reach Vero, it arrives with what was
asked and what was found, so she is reviewing rather than starting from zero.

### User stories

| ID | As a… | I want… | So that… | Acceptance |
|---|---|---|---|---|
| AN-01 | cleaner | to ask a question in Spanish and get a Spanish answer | I don't translate my own job | Answer language follows the asker, not the corpus |
| AN-02 | cleaner | answers that cite where they came from | I can check it | Every answer names its source article |
| AN-03 | cleaner | "I don't know, ask the office?" when it isn't written down | I'm not given an invented door code | Out-of-corpus questions refuse and offer escalation |
| AN-04 | owner | the agent to only ever read **my** content | a competitor's protocol can't leak into my crew's answers | Tenant filter applied **before** retrieval, never after |
| AN-05 | office | escalations to arrive with context | I review instead of investigate | Escalation carries question + retrieved candidates |

⏳ **Architecture pending `RAG-PRACTICE.md`.** The retrieval design will follow that research
rather than being invented here. The one thing already fixed regardless of what it says:
**tenant isolation is a pre-filter, not a post-filter** — filtering after retrieval means
another tenant's content was already read.

---

## 6. D3 — The feedback loop (R6): what is actually left

`routes/reviews.ts` and `review.model.ts` exist. Remaining:

| ID | As a… | I want… | Acceptance |
|---|---|---|---|
| FB-01 | customer | to attach photos to a complaint | Complaint carries evidence, not just prose |
| FB-02 | office | to see on-time numbers | Surfaced from the `onTime` logic that already exists in `dispatch.ts` / `provider-earnings.ts` |
| FB-03 | cleaner | to see my own rating | Read-only, own data |

This is the release that unparks D8 (coaching), whose only other prerequisite is D1.

---

## 7. Task list

Tasks are the unit of work. **Every task ends with: `pnpm run check` clean → a Fable review →
a screenshot → this file updated.** Nothing is "done" without all four.

### D0 — Land what is built
- [ ] T0.1 Review and merge PR #769 (R2), 72 files — *owner merges, per repo policy*
- [ ] T0.2 Run the property-guide address-key migration against **dev** first, then prod on the owner's approval
- [ ] T0.3 Backfill provider `hourlyRate` (all 0 today — R1's earnings screen shows its arithmetic against zero)
- [ ] T0.4 Publish the mobile OTA carrying merged R1+R2 mobile work

### D1 — Knowledge Base
> ⚠️ **The Knowledge Base already exists as a DEAD SCAFFOLD — verified 2026-09-04.** This
> changes the shape of D1 substantially. What is already there:
> - Menu entry: `src/features/navigation/menu.ts:87` → `/knowledge-base`, inside a
>   **Documentation** section gated on the `operations` permission.
> - Routes: `src/Private.tsx:251-253` → `KnowledgeBase` → `help-center`.
> - UI shell: `src/features/documentation/knowledge/` — `KnowledgeBase.tsx` (tabs),
>   `helpCenter/{HelpCenter,ArticlesCategories,Article,CardArticles,DropdownTools,ModalCreateCategory}.tsx`,
>   plus `slice.ts` and `types.ts` (`TKnowledgeBase`, `articleReadOnly`).
>
> What is NOT there — and this is the whole job:
> - **No backend at all.** No model, no route, no `api.ts`. Nothing persists.
> - **Content is hardcoded**: `ArticlesCategories.tsx:20` is a literal `const categories = [...]`.
> - **The "AI Agent" tab leads nowhere.** `KnowledgeBase.tsx` lists a tab
>   `{ id: "ai-agent", name: "AI Agent", link: "ai-agent" }` but `Private.tsx` routes only
>   `help-center`. Clicking it is a dead end today — and it is exactly where D2's Ask Neatr belongs.
> - No tenant scoping, no EN/ES, no publish state, no property scoping.
>
> So T1.4 is nearly free, and the real work is the backend plus replacing the mock. **Do not
> re-scaffold the UI** — reuse what is there.

- [ ] T1.1 Lock the five design decisions (§4) against the Fable critique
- [ ] T1.2 Model + migration, tenant-scoped, EN/ES bodies
- [ ] T1.3 API routes: list / get / create / update / publish, RBAC'd
- [ ] T1.4 Replace the hardcoded `categories` mock with real data (menu entry already exists)
- [ ] T1.5 Article editor (create/edit/publish, both languages) — extend the existing `Article.tsx`
- [ ] T1.6 Property-scoped articles wired to the existing property guide
- [ ] T1.7 Provider-facing read (web portal first — matches owner decision B on the kit)
- [ ] T1.8 Seed the Protocol content, including the six microfibers moved out of the kit form

### D2 — Ask Neatr
- [ ] T2.1 Retrieval layer per `RAG-PRACTICE.md`, tenant pre-filter
- [ ] T2.2 Golden-question set + evaluation harness before the agent ships
- [ ] T2.3 Agent tool + citations + refusal path
- [ ] T2.4 Escalation to the office carrying context
- [ ] T2.5 Mobile surface (OTA)

### D3 — Feedback loop
- [ ] T3.1 Complaints with photos
- [ ] T3.2 On-time numbers surfaced
- [ ] T3.3 Provider-facing rating read

### D4 — Pay and getting there
- [ ] T4.1 PTO balance (does not exist anywhere today)
- [ ] T4.2 Gusto deep-link
- [ ] T4.3 Commute / transit

### D5 — Availability and dispatch
- [ ] T5.1 Finish and wire PR #572 (currently 400 lines nothing calls)
- [ ] T5.2 Three-state days
- [ ] T5.3 Offers with expiry
- [ ] T5.4 Coverage board (web)

### D6 — Parallel work and the room
- [ ] T6.1 **Reduce scope** — mirrors the shipped extra-time feature; cheapest item, do it first
- [ ] T6.2 Task kinds and states (plain / dwell / cycle / blocked)
- [ ] T6.3 Room screen with guide folded in
- [ ] T6.4 Photo auto-classification
- [ ] T6.5 Voice notes → action items
- [ ] T6.6 Room-level crew claim

### D7 — Live help and announcements
- [ ] T7.1 LiveKit native integration + tenant support roster
- [ ] T7.2 Video announcements, must-watch vs good-to-know
- *(one native build; nothing here can ride an OTA)*

### D8 — Coaching agent
- [ ] T8.1 Unpark once D1 and D3 are delivered

---

## 8. How each task is verified

1. `pnpm run check` — 0 ESLint errors.
2. `pnpm run build` — succeeds.
3. Driven on **http://localhost:4104 against the `dev` database only.** No prod writes at any
   point; scripts refuse to run unless `MONGODB_DB_NAME=dev`.
4. **Screenshot** of the working surface, both light and dark theme where it is UI (the owner
   runs admin in dark mode).
5. **Fable adversarial review** of the diff before it is called done.
6. This file updated, and `.continue-here.md` in the worktree refreshed.

### What cannot be verified on localhost
Recorded honestly rather than pretended away — these need a different strategy:
- The prod property-guide migration (T0.2) — dev rehearsal, then owner-approved prod run.
- The mobile OTA (T0.4) — needs a real `eas update`.
- D7's native build — needs a real build, by definition.
- Anything asserting production data shape (e.g. every provider on `hourlyRate: 0`).
