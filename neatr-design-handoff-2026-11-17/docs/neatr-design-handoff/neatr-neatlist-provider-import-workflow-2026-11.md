# Neatr × Neatlist: Provider Import Workflow (prototype)

**Prototype:** `assets/neatr-control-center-prototype-neatlist.html#people` → People > Providers > **From Neatlist**  
**Source repos (local):** `C:\Users\Gg\Desktop\Passion\Neatlist\neatlist-FE`, `C:\Users\Gg\Desktop\Passion\Neatlist\NEATLIST-BE`  
**Neatr (target):** `C:\Users\Gg\Desktop\Passion\booking-fe` (booking-fe / Neatr control center)

## Why this connects

- **Neatlist** is the supply/marketplace side: cleaning pros create profiles, verify identity (Persona), run background checks (Checkr), list skills/expertise, service areas, availability, and open-to-work status. Employers find/apply/match through Neatlist.
- **Neatr** is the operations side: a cleaning business manages customers, providers/crew, schedule/dispatch, bookings, rules, and payroll.
- **The bridge:** a Neatr operator sources a vetted pro from Neatlist and brings them into their Neatr workforce without re-keying identity/check data.

This matches the existing Neatr pattern: `People > Providers` already has **From Neatlist** (placeholder) next to **Invite provider**, and booking-fe already has provider import plumbing (`src/backend/services/provider-import.service.ts`, idempotent by email, seeds default availability; mirrors the invite flow in `src/backend/routes/auth.ts`). BookingKoala CSV import (`src/lib/bookingkoala-providers-import.ts`) is the existing bulk-import precedent.

## What Neatlist already has (dots)

**Neatlist-BE**
- Profile aggregate: `src/profile/getProfile.ts` (`getUserFull`) joins account + common + individual + find/company/connection.
- Pro ("find") data: `src/common/user/types.ts` → `find` (expertise, skills, serviceArea lat/lng/city/state, openToJobs, language, background_check/insurance), `individual` (availability/schedule/transportation/contract/shift), `common` (address, verification), `account` (first/last/email/phone/image/role).
- Trust/verification: Persona inquiry/verification (`src/profile/persona/*`, `PERSONA_VERIFICATION`), Checkr background check (`src/checkr/*`), insurance.
- Admin/manage directory: `GET /api/v1/manage/users` (`src/manage/endpoints.ts`) with search/filters; returns joined user records. Auth is ADMIN/SUPPORT JWT.

**Neatlist-FE**
- Pro profile UI: `src/features/profile/*` (details, skills, service area, availability, verification drawer).
- Manage/admin: `src/features/manage/*` (user list/search).

## What Neatr already has (dots)

**booking-fe**
- Provider record: user role `Provider` + tenant membership + profile (name/email/phone) + `provider_availability`, `provider_skills`, `provider-location`.
- Import service: `src/backend/services/provider-import.service.ts` — `importOneProvider` (idempotent by email; refuses cross-tenant/role reassignment; creates user+membership+profile+default availability; removed-provider reactivation path; audited).
- CSV normalize precedent: `src/lib/bookingkoala-providers-import.ts` (parse/validate/map).
- Default availability seed: Mon–Fri 09:00–17:00 active (same as invite acceptance).
- People UI: `src/components/people/*` (list/detail) — the prototype’s “From Neatlist” is the design target.

## Proposed workflow (v1)

### 1) Entry
- Neatr operator goes to **People > Providers** and clicks **From Neatlist**.
- Neatr opens a “Import from Neatlist” picker (prototype modal).

### 2) Find a Neatlist pro
- Search Neatlist directory by **name, email, phone, or skill**.
- Results show: photo, name, city/service area, experience, rating signal, Persona verified, Checkr status, open-to-jobs.
- Source of truth: Neatlist profile (read-only in Neatr).

**Implementation option (recommended):** server-to-server Neatr→Neatlist lookup.
- New Neatr endpoint, e.g. `GET /api/v1/providers/neatlist/search?q=...` (Owner/Admin/Dispatcher).
- Neatr backend calls Neatlist with a service credential (scoped, read-only) and returns a normalized DTO. Do **not** expose Neatlist admin tokens to the browser.
- Alternative (later): signed “Import to Neatr” deep link from Neatlist pro profile.

### 3) Review trust & fit
Operator sees before importing:
- Identity/contact: name, email, phone, photo.
- Service fit: service area/city/ZIP, skills/expertise, experience, transport, languages, availability signal.
- Trust: Persona verification, Checkr background-check status (`clear` / `in_review` / not run), profile note.
- Neatr guardrails: “Already in Neatr” if email matches existing provider (idempotent).

### 4) Map to Neatr operations fields
Operator sets Neatr-owned fields (not copied blindly from Neatlist):
- Location / team (maps to Neatr location/coverage).
- Role (Cleaner/Lead) and provider type (Regular/Floater).
- Seed default availability (Mon–Fri 09:00–17:00) — same as existing import.
- Send Neatr invite (creates Invited provider; they set password / join workspace).

### 5) Import / invite (idempotent)
- Neatr calls `POST /api/v1/providers/import-neatlist` (or extends existing import route) with `{ neatlistUserId, email, name, phone, photo, locationId, teamId, type, role, seedAvailability, sendInvite }`.
- Server resolves by email (same rule as `importOneProvider`): create if missing; skip if same-tenant provider exists; error if email belongs to another account/tenant.
- Create/link: user + provider membership + profile (`ensureProviderProfile`) + default availability (`seedDefaultAvailability`) + audit record.
- Persist source linkage: `provider.source = { kind: "neatlist", neatlistUserId, importedAt, importedBy }` and store verification snapshot (Persona/Checkr status at import) for audit/display.
- Return outcome: `created | skipped | error`.

### 6) Post-import
- Provider appears in People > Providers with a **Neatlist** source chip.
- Status = Invited (if invite sent) or Active (if added directly) per business choice.
- Operator can open record, adjust availability/skills/team, and dispatch.
- Neatlist remains the marketplace profile; Neatr owns schedule, bookings, payroll, internal notes.

## Field mapping (v1)

| Neatlist (source) | Neatr (target) | Rule |
|---|---|---|
| `account.first_name/last_name` | `profile.first/last`, user name | Copy; Neatr can edit display name later. |
| `account.email` | user email (identity key) | Lowercase; idempotency key; never reassign across tenant/role. |
| `account.phone` | profile/phone | Copy digits/formatted; optional. |
| `account.image` | profile photo/avatar | Copy URL/reference; re-host later if needed. |
| `find.serviceArea` (city/state/latLng) | Neatr location/team suggestion | Suggest only; operator confirms location/team. |
| `find.skills` / expertise | provider skills/tags | Copy as suggested skills; map to Neatr skill IDs. |
| `find.openToJobs` | import eligibility signal | Show badge; do not hard-block (operator may have spoken). |
| `individual.availability/schedule/transportation` | availability / profile hints | Show as signal; seed Neatr default week on import (v1). |
| Persona verification | trust badge + snapshot | Copy status/snapshot; do not copy raw PII docs. |
| Checkr status | trust badge + snapshot | Copy status/result summary; do not copy full report payload. |
| Neatlist user `_id` | `provider.source.neatlistUserId` | Store linkage for refresh/audit. |

## States & edge cases

- **Open to work:** import/invite allowed.
- **Not open to jobs:** import allowed with warning (operator-confirmed).
- **Already in Neatr (same tenant, same email):** skip/no-op; show “Already in Neatr”.
- **Email belongs to another role/tenant:** hard error (existing `importOneProvider` rule).
- **Removed provider (same tenant):** reactivate path (existing rule) with audit.
- **Checkr in review / not clear:** allow import but surface status prominently; dispatch policy can gate later.
- **No Persona / no Checkr:** show missing verification; import decision is operator’s (policy configurable).
- **Duplicate import clicks:** idempotent by email + source id.

## Security / permissions

- Neatr permission: Owner/Admin (and optionally Dispatcher) only.
- Neatlist data is PII: server-to-server only; scoped service token; audit every search/import.
- Store only needed snapshot fields (verification statuses, ids, timestamps), not raw government ID / full Checkr report.
- Rate-limit search endpoint; log actor + tenant + neatlistUserId.

## Rollout

1. **Prototype (this):** UI/flow validation in `neatr-control-center-prototype-neatlist.html`.
2. **v1 (read + import):** Neatr search proxy + import endpoint + source linkage + audit + “Neatlist” chip in People list/detail.
3. **v1.1:** sync/refresh verification status (webhook or pull) and show stale snapshot time.
4. **v2:** deep link from Neatlist (“Add to Neatr”), bulk select, auto-suggest location by service area/ZIP.
5. **v2+:** availability mapping (Neatlist schedule → Neatr provider_availability) and skill taxonomy mapping.

## Open decisions

- Is the source Neatlist DB/API a shared internal service, or does Neatr get a scoped Neatlist “partner” API?
- Which Neatr roles can import (Dispatcher yes/no)?
- Do we block dispatch until Checkr clear / Persona verified, or only warn?
- Do we copy Neatlist photo into Neatr storage or reference URL?
- Should “From Neatlist” also support “Invite via Neatlist” (message/proposal) instead of only direct import?
