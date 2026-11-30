# 1. Introduction

**Feature.** A unique **Analytical ID** per customer, stable across their entire lifecycle — from pre-login onboarding through authenticated use. Created once; later calls must return that same ID, never a new one.

Customer Management Service exposes a new endpoint that takes a **device ID** and decides whether to **emit** a new Analytical ID (device not seen before) or **return** the existing one.

This draft covers only the Introduction and sequence diagram; other sections are placeholders.

**Device ID.** An app-installation identifier, not a persistent hardware ID — iOS `identifierForVendor` (resets if all vendor apps are deleted), or on Android/cross-platform a Firebase Installation ID / app-generated UUID (allocated fresh per install, not read from durable OS storage). Confirmed not cached: regenerated per install, so **uninstall + reinstall = new device ID**, conflicting with "stable for the whole lifecycle" — see Decisions.

**JWT claims.** Once authenticated, the JWT (signature/expiry already validated upstream at IPIM) carries `pingUsername`, `companyRim`, and `personalRim` directly as claims — for a team member, `personalRim` is empty/null. This means a complete, NOT-NULL-satisfying `AnalyticalIdFinal` row can be minted straight from the JWT alone, with no detour through `AnalyticalIdStaging`, whenever no `analyticalId` is linked yet for that `pingUsername` (see Decision 17).

**Ownership.**

| Concern | Owner |
|---|---|
| Analytical ID generation & lookup decision | Customer Management Service |
| Device ID → Analytical ID persistence | Customer Management Service (SQL Server / Azure SQL) |
| Device ID generation & storage | Mobile Application |

# 2. Architecture

## C2 diagram container diagram

_(TBD)_

## Sequence diagram

Draft of the decide-emit-or-return flow. Open: linking `customerId` once authenticated, deviceId lifecycle, error/race handling.

**Resolved: this call is the single, shared retrieval entry point for both owner and team member once logged in** (see Decision 16) — not under `/owner` any more, since it's no longer owner-exclusive. Logged-in callers (either role) send only the JWT; the JWT branch resolves `analyticalId` by `pingUsername` via `AnalyticalIdLookup` regardless of whether that row lives in `AnalyticalIdStaging` (owner, mid-onboarding) or `AnalyticalIdFinal` (promoted owner, or team member). The `deviceId`-only branch stays owner/pre-login-onboarding specific — a team member's client never has a reason to call it, since team members have no device-first anonymous phase.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant ONB as Onboarding Service
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage
participant kv as Azure Key Vault
participant OT as Open Text


note over front,store: Onboarding initialization
note over front : Application Enters Onboarding Flow
front ->> backend: POST /v1/analytical-id { deviceId, [JWT] }<br>(shared by owner and, once logged in, team member)

note over backend: JWT validity/signature already<br>checked upstream (IPIM) — not this service's concern
note over store: lookups below query AnalyticalIdLookup —<br>a view unioning Staging ∪ Final (see Decision 3)

alt JWT provided
    backend ->> backend: pingUsername, companyRim, personalRim<br>= extract claims from JWT (personalRim empty for team member)
    backend ->> store: lookup analyticalId by pingUsername
    alt found
        store -->> backend: analyticalId
        backend -->> front: 200 { analyticalId, isNew: false }
    else not found
        note over backend: no Staging detour needed — JWT already carries<br>companyRim (NOT NULL) and personalRim (see Decision 17)
        backend ->> backend: generate new analyticalId

        note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
        backend ->> kv: get encryption key
        kv -->> backend: key material
        backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key) if present [deterministic]

        backend ->> store: INSERT INTO AnalyticalIdFinal (pingUsername, deviceId,<br>companyRim, companyRimEncrypted, personalRim, personalRimEncrypted, analyticalId)
        store -->> backend: ack

        backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { companyRimEncrypted, personalRimEncrypted } }
        moe -->> backend: 200 { status: "success" }

        backend -->> front: 201 { analyticalId, isNew: true }
    end
else no JWT — deviceId only
    backend ->> store: is deviceId already linked to a pingUsername?
    alt already linked
        backend -->> front: 401 { error: "device already linked — authenticate to continue" }
    else not linked (anonymous)
        backend ->> store: lookup (deviceId, pingUsername = null)
        alt found
            store -->> backend: existing analyticalId
            backend -->> front: 200 { analyticalId, isNew: false }
        else not found
            backend ->> backend: generate new analyticalId
            backend ->> store: persist (deviceId, pingUsername = null, analyticalId)
            store -->> backend: ack
            backend -->> front: 201 { analyticalId, isNew: true }
        end
    end
end

note over front: Continue Onboarding Flow

note over front,store: Linking leadId

note over front : Phone Number Verification Step
front ->> ONB : Verify mobile with OTP POST: /admin/otp/phone/verify/_post

note over ONB : Validate OTP
note over ONB : Create Lead in OPCRM
ONB ->> backend : POST /v1/analytical-id/owner/link-lead { deviceId, leadID, <br>emailMarketingConsent, emailMarketingConsentTimestamp,<br>mobileMarketingConsent, mobileMarketingConsentTimestamp }

note over store: AnalyticalIdStaging only (pre-company-RIM, see Decision 3)
backend ->> store: lookup analyticalId by deviceId

alt deviceId not found
    store -->> backend: no mapping
    backend -->> ONB: 404 { error: "unknown deviceId" }
else deviceId found
    store -->> backend: analyticalId

    note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
    backend ->> kv: get encryption key
    kv -->> backend: key material
    backend ->> backend: leadIdEncrypted = encrypt(leadID, key) [deterministic]

    backend ->> store: update entry SET leadId = leadID,<br>leadIdEncrypted WHERE analyticalId
    store -->> backend: ack

    backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { emailMarketingConsent,<br>emailMarketingConsentTimestamp, mobileMarketingConsent,<br>mobileMarketingConsentTimestamp } }
    moe -->> backend: 200 { status: "success" }

    backend -->> ONB: 200 { analyticalId, linked: true }
end
ONB -->> front : Step Response

note over front,store: Linking ping_profile

note over front :  Ping Profile Creation

front ->> ONB : POST /admin/username/_post
note over ONB : Create Ping Profile
ONB ->> backend : POST /v1/analytical-id/owner/link-ping-profile { deviceId, ping-profile-name }

note over store: AnalyticalIdStaging only (pre-company-RIM, see Decision 3)
backend ->> store: lookup analyticalId by deviceId

alt deviceId not found
    store -->> backend: no mapping
    backend -->> ONB: 404 { error: "unknown deviceId" }
else deviceId found
    store -->> backend: analyticalId

    backend ->> store: update entry SET pingUsername = "ping-profile-name" WHERE analyticalId
    store -->> backend: ack

    backend -->> ONB: 200 { analyticalId, linked: true }
end
ONB -->> front : Step Response

note over front,store: Linking company details
note over OT : Create Company Step
note over OT : Create Customer in Phoenix
note over OT : Upload documents to EDMS
note over OT : Updage OPCRM
note over OT : Update ping role ONBOARDING to OWNER 
note over OT : Update Intuition
OT ->> backend : POST /v1/analytical-id/owner/link-company-details {leadId, companyRim, personalRim}

note over store: Promotion target — see Decision 3/13:<br>AnalyticalIdStaging (pre-company) → AnalyticalIdFinal (promoted)
backend ->> store: lookup AnalyticalIdStaging entry by leadId

alt not found in Staging
    backend ->> store: lookup AnalyticalIdFinal entry by leadId
    alt found in Final — already promoted (idempotent repeat)
        store -->> backend: analyticalId
        backend -->> OT: 200 { analyticalId, linked: true }
    else not found anywhere
        store -->> backend: no mapping
        backend -->> OT: 404 { error: "unknown leadId" }
    end
else found in Staging
    store -->> backend: analyticalId, deviceId, pingUsername,<br>leadId, leadIdEncrypted

    alt pingUsername is NULL (ping profile not linked yet — see Decision 19)
        backend -->> OT: 409 { error: "ping profile not yet linked — cannot complete onboarding" }
    else pingUsername present
        note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
        backend ->> kv: get encryption key
        kv -->> backend: key material
        backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key) [deterministic]

        note over backend,store: Promotion — single transaction
        backend ->> store: INSERT INTO AnalyticalIdFinal (analyticalId, deviceId,<br>pingUsername, leadId, leadIdEncrypted, companyRim,<br>companyRimEncrypted, personalRim, personalRimEncrypted)
        backend ->> store: DELETE FROM AnalyticalIdStaging WHERE analyticalId
        store -->> backend: ack (promotion committed)

        backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { companyRimEncrypted, personalRimEncrypted } }
        moe -->> backend: 200 { status: "success" }

        backend -->> OT: 200 { analyticalId, linked: true }
    end
end
:::

## Sequence diagram — Failed onboarding cleanup

Draft of the cleanup flow: when onboarding fails after a lead already exists, Open Text notifies Customer Mgmt Service by `leadId`. The local analyticalId entry is marked failed (not deleted, for audit); the MoEngage profile is hard-deleted via the Delete Users API.

::: mermaid
sequenceDiagram
autonumber
participant OT as Open Text
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage

OT ->> backend: POST /v1/analytical-id/owner/onboarding-failed { leadId }

note over store: ONBOARDING_FAILED only applies to AnalyticalIdStaging<br>(see Decision 3/13 — a promoted row can't be "failed")
backend ->> store: lookup AnalyticalIdStaging entry by leadId

alt not found in Staging
    backend ->> store: lookup AnalyticalIdFinal entry by leadId
    alt found in Final — already promoted (race, proposed)
        store -->> backend: analyticalId
        backend -->> OT: 409 { error: "already completed onboarding — cannot mark as failed" }
    else not found anywhere
        store -->> backend: no mapping
        backend -->> OT: 404 { error: "unknown leadId" }
    end
else found in Staging
    store -->> backend: analyticalId

    backend ->> store: update AnalyticalIdStaging entry<br>SET status = "ONBOARDING_FAILED" WHERE analyticalId
    store -->> backend: ack

    backend ->> moe: POST /customer/delete?app_id={app_id} { identity_type: "customer_id",<br>identity_value: analyticalId }
    moe -->> backend: 200 { status: "success" }

    backend -->> OT: 200 { analyticalId, deleted: true }
end
:::

## Sequence diagram — Team member Analytical ID (resolved: no dedicated flow needed)

**Resolved: removed entirely — there is no `POST /v1/analytical-id/team-member` generation call, and no dedicated retrieval call either.** Entitlement Service still creates the Ping Profile and stores team member details in its own store when an invite is accepted (`front ->> ENT: POST /team-member`, as before), but it **no longer calls Customer Mgmt Service at all** at that point — there is nothing for it to establish there yet.

A team member's `analyticalId` comes into existence the first time they log in and call the shared `POST /v1/analytical-id { [JWT] }` from the main Sequence diagram above: `pingUsername` isn't found yet → Decision 17's JWT branch generates the row directly into `AnalyticalIdFinal` (`companyRim` from the JWT, `personalRim` left `NULL` for this role, `companyRimEncrypted` pushed to MoEngage) → `201 { analyticalId, isNew: true }`. Every later login is a plain hit → `200`. This is exactly the same flow already drawn once for the legacy-owner backfill case, so it needs no separate diagram — see Decision 17 and Decision 18 for why one generation path now covers both.

# 3. Design & Implementation

## User Journey

_(link to figma)_

## Backlog

_(Provide the feature backlog)_

### Features

_(TBD)_

### Decisions

1. **Narrowed by later decisions: `deviceId` isn't reinstall-stable, but this now only matters pre-login.** Once `pingUsername` exists, retrieval goes through the JWT branch (Decision 9/16) and never looks at `deviceId` again — a reinstall post-login is a non-event. The remaining, still-open case: a reinstall **during** anonymous pre-login onboarding (before any `pingUsername` link) presents a new `deviceId`, orphaning the previous anonymous `AnalyticalIdStaging` row and minting a second one — losing whatever pre-login MoEngage tracking had accumulated on the first. Pre-login continuity stays best-effort; not resolved further here.
2. **Superseded by Decision 9.** The original question ("what if `deviceId` and `customerId` point to two different existing Analytical IDs") predates the mutually-exclusive JWT-vs-`deviceId` design. Decision 9 answers it by construction — the two are never cross-checked, `deviceId` is simply ignored whenever a JWT is present. Residual open question, not previously called out: is silently ignoring a mismatched `deviceId` (e.g. a device already linked to a *different* `pingUsername` than the one in the JWT) acceptable, or should that specific combination be flagged/logged as a possible anomaly rather than passed through silently?
3. **Resolved: two physical tables — `AnalyticalIdStaging` and `AnalyticalIdFinal` — plus a read-only union view, replacing the single-table assumption.** Motivation: the owner-onboarding model fills in fields gradually (`deviceId` → `leadId` → `pingUsername` → `companyRim`), while a team member's row gets everything at once on creation. Splitting the model so both paths land in the same complete-row shape removes that asymmetry.
   - **`AnalyticalIdStaging`** — owner-onboarding only, holds data collected before a company exists: `analyticalId` (PK), `deviceId`, `pingUsername`, `leadId`, `leadIdEncrypted`, the four consent fields, `status` (`IN_PROGRESS` | `ONBOARDING_FAILED`). Written by the main `/owner` call, `link-lead`, `link-ping-profile` — a row here never has `companyRim`, by definition.
   - **`AnalyticalIdFinal`** — the "real customer" table. `analyticalId` (PK), `companyRim`/`companyRimEncrypted` and `pingUsername` are **NOT NULL** — guaranteed present for every row regardless of how it got there. `deviceId`, `leadId`/`leadIdEncrypted`, `personalRim`/`personalRimEncrypted` stay nullable: populated for owner-origin rows (carried over at promotion, item 13), left `NULL` for team-member-origin rows (item 14).
   - **`AnalyticalIdLookup` (view)** — `SELECT ... FROM AnalyticalIdStaging UNION ALL SELECT ... FROM AnalyticalIdFinal`. Every *read* in this document (lookup by `deviceId`, `pingUsername`, or `leadId`) queries this view, never a table directly — a given key is never live in both tables at once, since promotion (item 13) is a single transaction that moves a row, not copies it. Only the staging-phase writes (`/owner`, `link-lead`, `link-ping-profile`) and the final-phase writes (promotion, team-member creation) target an underlying table directly.
4. **Resolved: `MoEngage customer_id = analyticalId`, and every Track User call — not just the first one — uses `update_existing_only: false` (the default).** Confirmed against MoEngage's docs: "if the `customer_id` does not exist, a new user is created with the attributes or events" (Data API request body) — this holds for *any* Data API call, Track User or Track Event alike. Originally scoped to "first lead linkage only," generalized after spotting a race: the mobile app's own MoEngage SDK may fire an `identifyUser`/event call tied to `analyticalId` right after the anonymous `deviceId`-only generation step, asynchronously from this backend's own Track User calls — so there's no reliable way to know, from MoEngage's internal processing order, which call actually arrives first. `update_existing_only: false` is idempotent either way (creates if missing, updates if present), so applying it unconditionally to every Track User call in every diagram removes the need to special-case "the first one" at all — there's no call in this document that should ever pass `update_existing_only: true`.
5. **Scope of "all attributes" sent to MoEngage.** Confirm exactly which fields go in that call — just the consent fields shown (`leadId` itself is no longer sent, per item 6), or the full attribute set accumulated on the local analyticalId entry so far? Either way, apply the no-internal-identifiers rule in item 6 to whatever's added.
6. **Resolved: `leadId` and `ping-profile-name` never leave Customer Mgmt Service, encrypted or not.** They exist purely as local linkage keys in the Customer Mgmt Service DB — tying `analyticalId` ↔ `deviceId` ↔ `pingUsername` ↔ `leadId` together — and are never sent to MoEngage in any form, so no encryption is needed for them. `companyRim`/`personalRim` are the ones that do cross to the external vendor (via `link-company-details`, or the shared endpoint's JWT-branch generation per Decisions 17–18), so they still get reversible, deterministic symmetric encryption before being sent — not a one-way hash (a hash can't be decrypted even with a key). Same plaintext always → same ciphertext, so the value stays joinable/matchable, and an authorized actor elsewhere in the system can decrypt `companyRimEncrypted`/`personalRimEncrypted` back using the same key. `analyticalId` itself is the one identifier sent to MoEngage in the clear (as `customer_id`) — it exists specifically to be the external-facing analytics identifier, not an internal one.
7. **Key management & encryption mode.** Key held in Azure Key Vault. Plain AES-ECB or AES-CBC-with-fixed-IV give determinism but leak patterns; recommend **AES-SIV** (RFC 5297) or similar deterministic-authenticated-encryption mode instead. Also confirm: is the key fetched from Key Vault per call, or cached in-process with rotation handled separately? And which other service/actor is authorized to decrypt `companyRimEncrypted`/`personalRimEncrypted` when reading it back from MoEngage?
8. **`ONBOARDING_FAILED` is a terminal marker on the `AnalyticalIdStaging` row — never promoted, never reaches `AnalyticalIdFinal`.** Updated per Decision 3: a failed onboarding is, by construction, always a Staging row — promotion can't have happened without `companyRim`, and `onboarding-failed` is now rejected (`409`) if the row already has been promoted (item 13). The row stays in Staging for audit, not deleted; only the MoEngage profile is hard-deleted (24h buffer, Delete Users API). Still open: if the same `leadId` retries onboarding later, does it reuse this `ONBOARDING_FAILED` Staging row (re-activating it, re-creating the MoEngage profile), or does retry always mint a fresh `analyticalId` / Staging row?
9. **Resolved: `POST /v1/analytical-id` (renamed from `/owner`, see Decision 16) runs one of two mutually exclusive paths — JWT, or `deviceId` — never a combined check between the two.**
   - **JWT provided** → extract `pingUsername` from the claim, look up `analyticalId` **by `pingUsername`**. Found → return it. Not found → **generate directly into `AnalyticalIdFinal`** (superseded; see Decision 17) rather than reject — the earlier `404` was dropped once it became clear the JWT itself carries everything `AnalyticalIdFinal` requires.
   - **No JWT (`deviceId` only)** → first check whether this `deviceId` is already linked to *any* `pingUsername`.
     - Already linked → **reject (`401`)**. This is a deliberate tightening from the earlier draft: rather than silently minting a fresh anonymous `analyticalId` for an unauthenticated caller on an already-linked device, the call is now rejected outright, forcing re-authentication. No more "two rows per `deviceId`" bookkeeping.
     - Not linked (anonymous/new device) → look up `(deviceId, pingUsername = null)`: found → return it; not found → generate a new `analyticalId` with `pingUsername = null`, persist, return it. Unchanged from the original pre-link behavior.
   - JWT signature/expiry validation happens upstream at IPIM, before the request reaches Customer Mgmt Service — out of scope here; this service only reads the already-trusted claim.
   - **Superseded: the JWT branch now can establish a linkage — the `deviceId`-only branch still can't.** Decision 17 changes "not found" on the JWT branch from a reject into a generation, specifically because the JWT supplies `companyRim`/`personalRim` directly, so this is a complete record, not a bare linkage stub. The `deviceId`-only branch is unaffected — it stays device-first, pre-identity, owner-only onboarding, and `link-lead`/`link-ping-profile`/`link-company-details`/`onboarding-failed` (all still under `/owner`) remain the only way a `pingUsername` linkage gets created on that side.
10. **Resolved: the team-member flow has no dedicated Customer Mgmt Service call at all — see Decision 18.** Entitlement Service (via the mobile app) still creates the Ping Profile and owns its own local store — a second system of record for team-member data, separate from the Customer Mgmt Service DB — but it never calls Customer Mgmt Service to do so. `analyticalId` creation is deferred entirely to first login (Decision 17/18).
    - **Resolved: lookup/create key is `pingUsername` alone, and it's unique per `pingUsername`** — not `(pingUsername, companyRim)`. Confirmed by the shared endpoint's JWT branch (Decision 16/17), keyed off the JWT's `pingUsername` claim: one row per `pingUsername`, full stop.
    - **Resolved: `companyRim` reaches MoEngage once, on first creation only.** Same pattern as the owner flow (item 6): stays plain in `AnalyticalIdFinal`, gets deterministically encrypted (`companyRimEncrypted`), pushed via Track User with `customer_id = analyticalId` — only on the `isNew: true` path (Decision 17), not on a plain lookup hit. `pingUsername` itself is never sent to MoEngage — consistent with item 6.
11. **Resolved: encrypted columns are written eagerly, not computed on demand.** `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted` are computed once, at the same time the plain value is first persisted (`link-lead`, `link-company-details`, or the shared endpoint's JWT-branch generation — Decision 17), and stored alongside the plain column in the Customer Mgmt Service DB. Every later consumer — the Response payload envelope, the MoEngage Track User call — reads the stored ciphertext directly; nothing re-encrypts per read or per send. This still leaves Decision 7's "fetched per call vs. cached" question open, but narrows it specifically to key material used at write time, since read paths no longer touch Key Vault at all.
12. **Proposed: cache the encryption key in-process, answering Decision 7's "per-call vs. cached" question for the write path.** Fetch from Key Vault happens once per Customer Mgmt Service instance (first write after cold start, or after cache expiry/invalidation), not on every `link-lead` / `link-company-details` / team-member write — all three diagrams now show a cache-check note before the Key Vault call. Open sub-items, not yet designed:
    - **Refresh policy** — TTL-based background refresh vs. lazy re-fetch on next write after expiry; exact interval not yet chosen.
    - **Rotation safety** — if Key Vault rotates the key, anything encrypted under the old key becomes undecryptable once the cache moves to the new one. Proposal: tag each encrypted column with the Key Vault secret version used to produce it, so decryption fetches/matches that version rather than assuming "whatever's cached now." Not designed further here.
    - **Cache tier** — in-memory per instance is assumed sufficient at expected volume; a shared cache (Redis etc.) would only be needed if cold-start fetch storms against Key Vault become a measured problem.
13. **Resolved: promotion from `AnalyticalIdStaging` to `AnalyticalIdFinal` is a single transaction, triggered by `link-company-details`.** `INSERT INTO AnalyticalIdFinal (...)` carries over every column already known from the Staging row (`analyticalId` unchanged, `deviceId`, `pingUsername`, `leadId`/`leadIdEncrypted`) plus the newly-encrypted `companyRim`/`personalRim`, immediately followed by `DELETE FROM AnalyticalIdStaging WHERE analyticalId`, both inside one DB transaction — never a window where the row exists in neither or both tables.
    - **Idempotency, resolved**: if `link-company-details` is called again for a `leadId` already promoted (not found in Staging, found in Final), treat it as an idempotent repeat — return the existing `{ analyticalId, linked: true }` without re-encrypting, re-promoting, or re-pushing to MoEngage. Avoids a duplicate Track User call on retry.
    - **`onboarding-failed` after promotion — proposed, flagging for confirmation**: if Open Text calls `onboarding-failed` for a `leadId` that's already promoted (a race — the success path won concurrently with a stale failure signal), reject with `409` rather than silently no-opping or, worse, hard-deleting a now-real customer's MoEngage profile. Open: should this also raise an alert, since it means two systems disagree about whether onboarding succeeded?
14. **Resolved: a team member never gets a `personalRim`, by construction of the JWT itself.** The JWT's `personalRim` claim is empty/null for a team member (confirmed — see the new "JWT claims" note in the Introduction), not merely omitted by the Entitlement Service generation call. `personalRim`/`personalRimEncrypted` stay `NULL` in `AnalyticalIdFinal` for that origin because there is structurally nothing to populate them with, for either the generation flow or the JWT-driven backfill in Decision 17.
15. **Open, optional: `origin` discriminator column in `AnalyticalIdFinal`?** Not required for any functionality described so far — the NOT NULL columns already guarantee the same shape regardless of how a row got there — but an `origin` (`OWNER_PROMOTED` | `TEAM_MEMBER`) column would let audits/analytics distinguish the two without inferring it from which nullable columns happen to be populated. Proposed as nice-to-have, not blocking.
16. **Resolved: retrieval for a logged-in user is unified between owner and team member — one endpoint, renamed out of `/owner`.** `POST /v1/analytical-id/owner { deviceId, [JWT] }` becomes `POST /v1/analytical-id { deviceId, [JWT] }`. Rationale: the JWT branch's logic (extract `pingUsername`, resolve via `AnalyticalIdLookup`, return or `404`) was already identical for both roles once Decision 3 unified the storage model behind one view — a team member's row in `AnalyticalIdFinal` and a promoted owner's row in the same table are indistinguishable to this lookup. Making the URL shared, not just the logic, removes the now-redundant `GET /v1/analytical-id/team-member` entirely.
    - The `deviceId`-only (no JWT) branch is unaffected and stays owner/pre-login-onboarding specific; `/v1/analytical-id/owner/link-*` and `/v1/analytical-id/owner/onboarding-failed` are also unaffected — those remain genuinely owner-only steps, and keeping `/owner` in their path now usefully contrasts with the shared top-level retrieval call.
    - **Superseded by Decision 18**: `POST /v1/analytical-id/team-member` (generation) no longer exists — see below.
17. **Resolved: the shared JWT branch generates directly into `AnalyticalIdFinal` when `pingUsername` isn't found — no `AnalyticalIdStaging` detour, and no role distinction needed.** Motivation: handles an already-authenticated customer (owner or team member) who has no `analyticalId` yet — originally scoped as a legacy-owner backfill case, now also the **sole** creation path for team members (Decision 18). Since the JWT itself carries `pingUsername`, `companyRim`, and `personalRim` as claims (Introduction, "JWT claims"), the generated row satisfies `AnalyticalIdFinal`'s NOT NULL constraints (`companyRim`, `pingUsername`) immediately, using `encrypt()` + the cached Key Vault key (Decision 12) exactly like every other write path, then pushes `companyRimEncrypted`/`personalRimEncrypted` to MoEngage same as a normal creation (`201`, `isNew: true`).
    - This supersedes the two concerns raised before this was answered: (a) **no indefinite incomplete row** — unlike a hypothetical Staging-based backfill, there's nothing left unfilled, so there's no new "stuck" state to design around; (b) **no role claim needed** — a team member's generated row is simply shaped exactly like today's team-member rows (`personalRim = NULL`, see item 14), so the same logic is correct for both roles without having to tell them apart.
    - `deviceId`, if sent alongside the JWT, is stored too (nullable column, already supports this for owner-origin rows) — harmless either way, useful for audit.
18. **Resolved: the dedicated `POST /v1/analytical-id/team-member` generation call is removed entirely — team-member creation now happens only via Decision 17's JWT-branch generation, at first login.** Once the JWT branch could generate a complete `AnalyticalIdFinal` row for *any* authenticated role, having Entitlement Service separately call Customer Mgmt Service at invite-acceptance time became redundant — it would only create a row nobody reads until first login anyway. Entitlement Service's own responsibilities (create Ping Profile, persist team member details in its own store) are unchanged; it simply stops calling Customer Mgmt Service.
    - **Resolved: the timing shift is fine for team members.** The team member's `companyRimEncrypted` MoEngage profile now appears at first login rather than at invite acceptance, but MoEngage profiles exist to profile *in-app behavior* — a team member has none to track before they ever open the app, so there's nothing lost by waiting for login.
    - **This is exactly why the owner side can't work the same way.** An owner's `analyticalId`/MoEngage profile must exist from the very start of the device-first, pre-login onboarding flow (the main Sequence diagram's `deviceId`-only branch) specifically *because* there's in-app behavior worth tracking during onboarding itself, before any JWT exists — matching the Feature description's "stable across the entire lifecycle, pre-login onboarding through authenticated use." Team members have no such pre-login phase at all, which is the real reason their creation could be deferred to first login while an owner's can't.
    - **Narrowed, per the MoEngage SDK behavior (Decision 4): mostly not a gap.** The `deviceId`-only generation step itself pushes nothing via this backend's Track User calls — the first one is still `link-lead` — but the mobile app's own MoEngage SDK identifies the user with `analyticalId` as soon as it's returned, and any SDK-side event under that `customer_id` auto-creates the MoEngage profile per the docs cited in Decision 4. So a profile does exist from the start in practice, just created by the client SDK rather than this backend; the backend's role is only to enrich it with attributes once it has something to add (`link-lead` onward). Still worth a one-line confirmation at the forum that this client-side identify-on-generation actually happens as assumed — it's a mobile-app behavior, not something this document specifies or controls.
19. **Resolved, newly found during review: promotion now guards against `pingUsername` being unset.** `link-company-details` and `link-ping-profile` are called independently by two different external systems (Open Text and Onboarding Service respectively) — nothing previously enforced that `link-ping-profile` completes first, yet promotion (Decision 13) inserts into `AnalyticalIdFinal`, where `pingUsername` is **NOT NULL** (Decision 3). If Open Text called `link-company-details` before `pingUsername` was ever linked, the promotion would have violated that constraint. Fixed: the promotion step now checks `pingUsername IS NULL` on the Staging row first and rejects with `409` ("ping profile not yet linked") instead of attempting the insert. Open: is out-of-order arrival expected to happen in practice given how Open Text/Onboarding Service are sequenced upstream, or is this purely a defensive guard for a case that can't actually occur?

### Tests

_(provide Tests link)_

## Response payload

Every `/v1/analytical-id/*` call that resolves to an `analyticalId` — the shared `POST /v1/analytical-id` lookup/generate call (owner and, post-login, team member — Decisions 16–18) and each `/owner/link-*` call — returns the **same envelope**: the full set of data points currently known for that `analyticalId` record, not just the field that specific call just touched. Callers (mobile app, Onboarding Service, Open Text, Entitlement Service) always see complete current state without a separate fetch.

```json
{
  "analyticalId": "string",
  "isNew": true,
  "leadIdEncrypted": "string | null",
  "companyRimEncrypted": "string | null",
  "personalRimEncrypted": "string | null",
  "status": "ACTIVE | ONBOARDING_FAILED"
}
```

- `analyticalId` — sent in the clear. It's the one identifier meant to be externally visible (same value used as `customer_id` in MoEngage).
- `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted` — same deterministic symmetric encryption as the MoEngage payloads (Decisions 6–7), `null` until that linkage step has happened. **Stored eagerly**: encrypted at the moment the plain value is written (same `update`/`persist`/`INSERT` call — see the `link-lead`, `link-company-details`, and shared-endpoint JWT-branch generation diagrams), not recomputed per read or per MoEngage push. Responses and MoEngage calls both just read the already-encrypted column. One rule applies everywhere a value crosses *any* service boundary — external vendor or internal caller: the raw value lives only in the Customer Mgmt Service DB, every other party only ever sees the encrypted form.
- `isNew` / `linked` / `deleted` — the call-specific outcome flag, unchanged from what's already in each sequence diagram.
- A field not yet linked is `null`, not omitted — so callers can distinguish "not known yet" from a response-shape error.
- `status` is **derived**, not a stored column read as-is: `AnalyticalIdStaging` has a real `status` column (`IN_PROGRESS` | `ONBOARDING_FAILED`, Decision 3), but `AnalyticalIdFinal` has none — a row there is implicitly active. The envelope reports `"ONBOARDING_FAILED"` only when the backing row is a Staging row with that status; otherwise `"ACTIVE"` is synthesized by the response layer itself, not read from any column.

**Open — not yet resolved, flagging rather than deciding silently:** this reopens Decision 6's "`leadId`/`pingUsername` never leave Customer Mgmt Service, encrypted or not." That rule was scoped to MoEngage specifically. Returning `leadIdEncrypted` here extends it to internal callers too. By the same logic, should `pingUsername` get the same treatment (`pingUsernameEncrypted` added to the envelope), or does it stay excluded entirely as Decision 6 currently states? The draft above includes `leadIdEncrypted` per your instruction but omits `pingUsernameEncrypted` for symmetry with Decision 6 — confirm whether that asymmetry is intended or whether `pingUsername` should join the envelope too.

## API definition

_(link to swagger)_
