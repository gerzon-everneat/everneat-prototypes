# KB-PLAN — Revision 1

**2026-09-04. Supersedes `KB-PLAN.md` wherever the two conflict. Read this second, and treat
it as the current plan.**

Two agents ran against the real code: an adversarial Fable critique of the sequence, and a
RAG-practice research pass (`RAG-PRACTICE.md`). Both changed the plan materially.

---

## 1. The sequence was wrong in nine places

### R1. PR #769 is MERGED (2026-09-03 19:30Z), not open

Verified twice — `gh pr view` state *and* by content on `origin/main`. R2's server work is
fully landed, including `scripts/migrations/2026-09-01-property-guide-address-key.ts` and the
npm alias `migrate:property-guide-key`.

*(An earlier probe of mine reported the migration missing. It used the wrong path —
`src/backend/scripts/migrations/` instead of `scripts/migrations/`. The probe lied, not the
repo. Third time this pattern has cost time; check the path before believing a negative.)*

**So D0 contains almost no engineering.** What is left:

- **The migration run** — dry-runs by default, needs `--prod --write`, and **drops the unique
  index on `{tenantId, customerAddress}`**. Ambiguous guides are skipped loudly, and which ones
  are ambiguous is only knowable against prod data. An owner-approved prod write event.
- **The `hourlyRate` backfill — not a script.** `PATCH /providers/:id` writes
  `provider_rate_history` (`providers.ts:1153-1161`) and `recordProviderAudit("rate.change")`
  (`:1187-1191`). An `updateMany` skips both, so the first number a cleaner ever sees on the
  earnings screen would carry no record of who set it. And the values are Vero's, not ours.
  **This is a data request to a human, sitting on the critical path.**

### R2. The highest-value R2 fix is missing from the plan, and it is nearly free

Mobile calls `/property-guides/for-booking/${bookingId}` with **no `?locale=`**
(`jobs/api.ts:47-49`); `baseApi.prepareHeaders` sets no locale (`baseApi.ts:11-19`); and
`wantsTranslation` requires that query param (`property-guides.ts:32-34`).

**Translate-on-read — one of the four things R2 was supposed to unlock — is live on the server
and unreachable from the app it was built for. The Spanish cleaner reads English guides
today.** One query param, OTA-able. It belongs in D0.

The server also has no record of a provider's UI language: `appLanguage` is SecureStore-only
(`locale.ts:51-71`), and `updateMe` sends `languages` meaning *skills*, not locale.

### R3. R2 landed 72 files and zero rows in `feature-effects.md`

The pre-save hook touching all five creation paths plus clone (`booking.model.ts:846-902`) is
exactly what that registry exists for. Worse, registry line 255 still records the Protocol tab
as empty for both public paths — **R2 closed that, so the invariant is now false.**

Updating the registry is a **precondition** to D1, not a follow-up. Building the Knowledge Base
on unregistered R2 semantics is building on invariants nobody wrote down.

### R4. "Protocol" already means three different things here

| Shape | What it is |
|---|---|
| `checklist_space_types` + `checklist_tasks` | flat name lists, seeded into `wizardSnapshot.protocol.spaces[]` |
| `property-guide.protocolSpaces[]` | the per-address room spine |
| `booking.protocol[]` | execution state (`IProtocolExecution`) |

R0.5's Protocol is the company **standard** — a fourth meaning.

**The expensive mistake is modelling the standard as another room/task tree, or letting KB
content flow into the first two.** The pre-save hook then copies it into every booking forever,
and `replaceExisting` on `repeatedFromId` writes it back over the property.

**The KB must be the referent that tasks point at, never a parallel tree.**

### R5. R2.5 has no identity it can run as, and two incompatible API-key regimes

Every agent mount is `agentIdentityFromJwt` (Owner/Admin — `rbac-policy.ts:30`) or
`agentIdentityFromGuest`. **There is no Provider path at all.**

And the conversational agents require the *tenant's own* `ai_settings.anthropicApiKey` or
return 412 (`customer-booking-agent.ts:165-169`), while guide translation and classify-note use
the *platform* key. Ask Neatr at 6:40 AM on a tenant that never pasted a key is a 412.

**Decide whose bill this lands on before D2 starts** — it also decides rate-limiter keying and
whether the feature exists at all for most tenants.

### R6. R6 is smaller again, and it has a live security hole

- `/provider-earnings/ontime` exists **and mobile already consumes it** (`earnings/api.ts:34-44`)
- `job-issues` already carries `images[]` up to 10 — provider-side complaints with photos are built
- Actually missing: customer-side complaints, and a per-provider review aggregate
- ⚠️ **`GET /reviews/by-booking` has no role filter beyond tenant** (`reviews.ts:177-201`) —
  **any Provider can read any booking's review, including `tipAmount`.** Report separately; this
  is not Knowledge Base work.

### R7. "Finish and wire #572" inverts a dependency

#572 is dated 2026-08-12 and unwired. Since then `booking-availability-guard.service.ts`,
`time-off-availability.service.ts`, the crew-aware conflict invariant, and the 09-02
service-area rebuild all landed. Wiring a three-week-stale capacity engine **adds a sixth slot
generator that can disagree with the five**. Re-derive against `freeIntervalsFor`; do not
"finish".

### R8. R3 as written is partly cancelled by R1's own decisions

"Offers with expiry" contradicts owner decisions C and D (W-2 crew: scheduled, not offered),
and `dispatch: [OWNER, ADMIN]` means providers never see the ranking. **R3 needs re-scoping
before it is estimated.**

### R9. Two R4/R5 corrections

`GET /gusto/flows-token` mints `flow_type: "company_onboarding"` — an admin flow; a provider
paystub deep-link is a different flow type against the employee uuid. PTO balance is an
**accrual policy** before it is a model. R5's "Reduce scope" must move **both** price fields in
one write, or it recreates the divergence bug the extra-time invariant exists to prevent.

**Sound and unchanged:** D2 before D3; D4 before D5; D7 as one native build.

---

## 2. The Knowledge Base is a dead shell that implies the WRONG model

Proven in the running app on `localhost:4104` (screenshots taken):

- `/documentation/knowledge-base/help-center` renders **"Category 1 / Article 1 / Article 2 /
  Article 2"** with Terms-of-Service filler and `label1`/`label2` chips
- **Clicking "AI Agent" renders a completely blank page** — the tab is declared in
  `KnowledgeBase.tsx:6-7` but has no route in `Private.tsx:251-256`
- `Article.tsx:14-18` hardcodes categories Products/Partnerships/Shipping; `:87` hardcodes
  "Last update: Mon 17, April 2025"
- No `api.ts`, no backend route, nothing in `ALLOWED_COLLECTIONS`
- It is present even in `freeMenu` (`menu.ts:162-165`)

⚠️ **The one field worth keeping is also a security trap.** `TEditArticle.visible: "customer" |
"provider" | "internal"` (`types.ts:5`) is the right *idea* and a **client-side field** — which
`security.md` says a gate must never be. Audience must be a server gate, enforced at the route
**and again** at the retrieval tool.

---

## 3. The six decisions, now answered

| # | Decision | Answer |
|---|---|---|
| 1 | Unit of content, vs the three Protocol shapes | **Prose articles.** Add a nullable `articleId` on `checklist_tasks` and `protocolSpaces[].tasks[]` pointing AT the KB. The KB never owns task rows |
| 2 | Per-tenant or platform-level | **Per-tenant only.** Everneat's microfiber system is one tenant's content — the same conclusion the kit catalogue reached. Starter content is *copied through the same CRUD*, never a hidden read-only base layer (a platform row violates "tenantId in every query") |
| 3 | Audience | **Server gate, twice.** Retrieval scoped to the caller's *assigned bookings* — stricter than the read route, which today checks tenant only (`property-guides.ts:130-132`), meaning any provider can read any lockbox code |
| 4 | Language | **Translate on write, office-reviewed.** The only option where a human sees the Spanish before a cleaner acts on it — and it keeps lexical matching working in both languages |
| 5 | Versioning | **Immutable published revisions + a current pointer.** R4.6's must-watch, coaching's "what good is", and judging a 09-01 booking against the 09-01 standard all need it. Retrofitting under a retrieval cache keyed on article id is the expensive path |
| 6 | Retrieval mechanics | **No vector store** — see §4 |

---

## 4. Retrieval: do NOT build a vector RAG pipeline

Anthropic's own contextual-retrieval post — the canonical argument *for* investing in retrieval
— rules it out at our size: for knowledge bases under roughly 200k tokens you can include the
whole thing in the prompt and skip RAG entirely. One tenant's KB is a few hundred short
articles.

What to build instead:

1. **Articles, not chunks.** No splitter. Chroma's chunking study found a 7–8% token-level
   precision ceiling across every strategy tested; our authored sections already *are* the
   semantically-complete units a chunker is trying to synthesise.
2. **Tenant isolation is a pre-filter through one choke-point function, `tenantId` from the
   JWT.** Post-filtering is a security hole — foreign documents cross the process boundary
   before your code drops them — and it fails *silently*, returning empty sets that look
   exactly like missing content.
3. **Route structured questions away from search.** "What's the code at the house I'm at today"
   is `booking → propertyId → article`: a join. Free accuracy, and it keeps access codes off
   any fuzzy path.
4. **Lexical (BM25) primary, vectors deferred.** Our high-stakes vocabulary is codes, unit
   numbers ("5C" vs "5D") and colour-as-identifier — the documented embedding weak spot. Add
   fusion only if eval shows Spanish-paraphrase recall@10 < 0.90.
5. **Its own `cache_control` block**, exactly like the existing `TENANT CATALOG` block
   (`customer-booking-agent.service.ts:157-163`). It must **not** be folded into
   `customInstructions` — that block is contractually "additive only", capped at 2000 chars,
   and a test asserts its framing.
6. **Citations API, not "please cite".** An empty candidate set produces a *structural*
   refusal, not a prompt hope.
7. **No write or send tools.** Private data plus semi-trusted property notes: removing external
   communication is the only reliable mitigation.
8. **`access.code` is omitted from retrieval**, mirroring `extractTranslatable`, which
   deliberately never translates a lockbox code.

Rejected with reasons (full detail in `RAG-PRACTICE.md`): HyDE, multi-query, hosted reranker,
contextual retrieval (it repairs chunking we are not doing), per-tenant indexes, RAGAS-first.

---

## 5. Registry invariants the KB puts at risk

- Agent `customInstructions` is **additive only**, own cache block, framing asserted by a test
- `GET /ai/settings` must never return internal fields to an anonymous caller
- No `pm_` tokens in tool output → same principle: no `access.code` in retrieval
- Blob paths must stay under `tenants/{tenantId}/…` or the orphan sweeper cannot see KB media
- Booking's R2 pre-save invariant is **unwritten** — collide with it and nothing warns you
- Extra-time's "both price fields in one write" governs R5 reduce-scope
- Customers are never in `scope=group`/`staff` threads → Ask Neatr escalation is
  provider↔office, never the customer's booking chat
- New notification events go in **both** catalogs (governance test)

---

## 6. Revised D0 — replaces the D0 in `KB-PLAN.md` §7

- [x] T0.1 ~~Merge #769~~ — **already merged 2026-09-03**
- [ ] T0.2 Send `?locale=` from mobile so R2's translate-on-read actually works (OTA, ~1 line)
- [ ] T0.3 Write R2's rows into `feature-effects.md`; correct the now-false line 255
- [ ] T0.4 Property-guide migration — prod dry run (read-only) **with the owner present**, then
      write only on an explicit go-ahead
- [ ] T0.5 `hourlyRate` — **request the real values from Vero**, then per-provider `PATCH`
      (never `updateMany`, or the audit trail is lost)
- [ ] T0.6 Mobile OTA — only on an explicit say-so
- [ ] T0.7 *(separate report, not KB work)* `GET /reviews/by-booking` role filter

---

## 7. What cannot be tested on localhost

Beyond the list in `KB-PLAN.md` §8, the review added: OTA delivery (`runtimeVersion` is a fixed
string in `app.json:15`; whether native matches the last store build is only knowable from
EAS), translate-on-read spend and cache hit rate, prompt-cache behaviour (`cache_control` only
appears in real API usage fields — mocks never serialize it), Google Docs import (needs the
tenant's own OAuth grant), Gusto demo-vs-live, and R1's behavioural success signal.

**And the one that governs the schedule: there is no corpus.** Retrieval quality cannot be
evaluated until the Protocol exists, and **that content is authored by Vero, not by
engineering.** It sits on D2's critical path. Ask for it now.
