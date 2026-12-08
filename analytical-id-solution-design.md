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

## Sequence diagram — Get Analytical ID without JWT (pre-login onboarding init)

Draft of the decide-emit-or-return flow. Open: error/race handling.

`POST /v1/analytical-id` is a single endpoint; this section covers the call made before the caller is authenticated — `deviceId` only, no JWT yet. This is owner/pre-login-onboarding specific: `deviceId` is the only identity available, so it drives the lookup directly. Team members have no anonymous, device-first phase, so their client never makes this call — see "Get Analytical ID with JWT" below for the same endpoint called with a JWT. A successful call here is followed by the three onboarding-linking diagrams that follow.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB

front ->> backend: POST /v1/analytical-id { deviceId }<br>(no JWT — pre-login, owner-only onboarding init)

note over store: lookup queries AnalyticalIdLookup —<br>a view unioning Staging ∪ Final (see Decision 3)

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
:::

## Sequence diagram — Linking leadId

Phone number verification during onboarding: once OTP is validated and a lead is created in OPCRM, Onboarding Service links that `leadId` to the `analyticalId` already established in the previous section.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant ONB as Onboarding Service
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage
participant kv as Azure Key Vault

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
:::

## Sequence diagram — Linking ping profile

Ping Profile creation: once the mobile app creates a Ping username, Onboarding Service links it to the `analyticalId`, giving the Staging row its `pingUsername`.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant ONB as Onboarding Service
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB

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
:::

## Sequence diagram — Linking company details

Company creation: once Open Text has created the company in Phoenix, uploaded documents to EDMS, updated OPCRM, promoted the Ping role from ONBOARDING to OWNER, and updated Intuition, it links `companyRim`/`personalRim` to the `analyticalId` — promoting the Staging row to `AnalyticalIdFinal`.

::: mermaid
sequenceDiagram
autonumber
participant OT as Open Text
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage
participant kv as Azure Key Vault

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

## Sequence diagram — Get Analytical ID with JWT (logged in)

The same `POST /v1/analytical-id` endpoint, called once the caller is authenticated — owner or team member. `deviceId` is still sent (the client always has one) but only stored for audit; the lookup itself uses `pingUsername` from the JWT claim, via `AnalyticalIdLookup` — so it doesn't matter whether the row belongs to an owner still mid-onboarding, a promoted owner, or a team member. This call can happen any time after login — first team-member login, a returning owner reopening the app, and so on — independent of the onboarding flow in the previous section.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage
participant kv as Azure Key Vault

front ->> backend: POST /v1/analytical-id { deviceId, JWT }<br>(logged in — owner or team member)

note over backend: JWT validity/signature already<br>checked upstream (IPIM) — not this service's concern
note over store: lookup queries AnalyticalIdLookup —<br>a view unioning Staging ∪ Final (see Decision 3)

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

## Team member Analytical ID (no dedicated flow)

There is no `POST /v1/analytical-id/team-member` generation call, and no dedicated retrieval call either. Entitlement Service creates the Ping Profile and stores team member details in its own store when an invite is accepted (`front ->> ENT: POST /team-member`), and does not call Customer Mgmt Service at that point — there is nothing for it to establish there yet.

A team member's `analyticalId` comes into existence the first time they log in and call the shared `POST /v1/analytical-id { [JWT] }` from the Get Analytical ID with JWT diagram above: `pingUsername` isn't found yet → Decision 17's JWT branch generates the row directly into `AnalyticalIdFinal` (`companyRim` from the JWT, `personalRim` left `NULL` for this role, `companyRimEncrypted` pushed to MoEngage) → `201 { analyticalId, isNew: true }`. Every later login is a plain hit → `200`. See Decision 17 and Decision 18 for how one generation path covers both roles, needing no separate diagram here.

# 3. Design & Implementation

## User Journey

_(link to figma)_

## Backlog

_(Provide the feature backlog)_

### Features

_(TBD)_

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
- `isNew` / `linked` / `deleted` — the call-specific outcome flag, as shown in each sequence diagram.
- A field not yet linked is `null`, not omitted — so callers can distinguish "not known yet" from a response-shape error.
- `status` is **derived**, not a stored column read as-is: `AnalyticalIdStaging` has a real `status` column (`IN_PROGRESS` | `ONBOARDING_FAILED`, Decision 3), but `AnalyticalIdFinal` has none — a row there is implicitly active. The envelope reports `"ONBOARDING_FAILED"` only when the backing row is a Staging row with that status; otherwise `"ACTIVE"` is synthesized by the response layer itself, not read from any column.

**Open — not yet resolved:** this reopens Decision 6's rule that `leadId`/`pingUsername` never leave Customer Mgmt Service, encrypted or not. That rule was scoped to MoEngage specifically; returning `leadIdEncrypted` here extends it to internal callers too. By the same logic, should `pingUsername` get the same treatment (`pingUsernameEncrypted` added to the envelope), or does it stay excluded entirely as Decision 6 states? The envelope above includes `leadIdEncrypted` but omits `pingUsernameEncrypted` for symmetry with Decision 6 — confirm whether that asymmetry is intended or whether `pingUsername` should join the envelope too.

## Endpoints

All endpoints below live on Customer Mgmt Service, under `/v1/analytical-id`. Every response that resolves to an `analyticalId` uses the envelope defined in Response payload above; each entry here lists which of those fields are actually populated for that specific call, plus the call-specific outcome flag it adds (`isNew`, `linked`, or `deleted`).

### `POST /v1/analytical-id` — no JWT (pre-login onboarding init)

**Input**
- `deviceId` (string, required)

**Output**
- `200` / `201` — `analyticalId`, `isNew`. `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted` are always `null` here (an anonymous row has none of them yet). `status: "ACTIVE"`.
- `401` — `{ error: "device already linked — authenticate to continue" }` (no envelope — this `deviceId` is already linked to a `pingUsername`; re-authenticate and use the JWT endpoint below instead).

### `POST /v1/analytical-id` — with JWT (logged in)

**Input**
- `deviceId` (string, required — stored for audit, not used for lookup)
- JWT (required; claims used: `pingUsername`, `companyRim`, `personalRim` — `personalRim` empty for a team member)

**Output**
- `200` / `201` — `analyticalId`, `isNew`. `companyRimEncrypted` is populated the moment `isNew: true` (freshly generated); `personalRimEncrypted` likewise, or `null` for a team member. `leadIdEncrypted` is always `null` on this path — this call never carries a `leadId`. `status: "ACTIVE"` (an `AnalyticalIdFinal` row has no failed state).

### `POST /v1/analytical-id/owner/link-lead`

**Input**
- `deviceId` (string, required)
- `leadID` (string, required)
- `emailMarketingConsent` (boolean), `emailMarketingConsentTimestamp` (string)
- `mobileMarketingConsent` (boolean), `mobileMarketingConsentTimestamp` (string)

**Output**
- `200` — `analyticalId`, `linked: true`, `leadIdEncrypted` (now populated). `companyRimEncrypted`/`personalRimEncrypted` still `null` (pre-company). `status: "ACTIVE"`.
- `404` — `{ error: "unknown deviceId" }` (no envelope).

### `POST /v1/analytical-id/owner/link-ping-profile`

**Input**
- `deviceId` (string, required)
- `ping-profile-name` (string, required)

**Output**
- `200` — `analyticalId`, `linked: true`. `leadIdEncrypted` carries over if already set by `link-lead`; `companyRimEncrypted`/`personalRimEncrypted` still `null`. `status: "ACTIVE"`.
- `404` — `{ error: "unknown deviceId" }` (no envelope).

### `POST /v1/analytical-id/owner/link-company-details`

**Input**
- `leadId` (string, required)
- `companyRim` (string, required)
- `personalRim` (string, optional)

**Output**
- `200` — `analyticalId`, `linked: true`, now with `companyRimEncrypted`/`personalRimEncrypted` populated (promotion to `AnalyticalIdFinal` just happened) and `leadIdEncrypted` carried over. `status: "ACTIVE"`. Returned unchanged on an idempotent repeat call for an already-promoted `leadId` (Decision 13).
- `404` — `{ error: "unknown leadId" }` (no envelope).
- `409` — `{ error: "ping profile not yet linked — cannot complete onboarding" }` (no envelope — `pingUsername` isn't set yet on the Staging row, see Decision 19).

### `POST /v1/analytical-id/owner/onboarding-failed`

**Input**
- `leadId` (string, required)

**Output**
- `200` — `analyticalId`, `deleted: true`. `status` becomes `"ONBOARDING_FAILED"` on the underlying Staging row (see Decision 8). Open: whether this response should also carry the full envelope, for consistency with the other calls above.
- `404` — `{ error: "unknown leadId" }` (no envelope).
- `409` — `{ error: "already completed onboarding — cannot mark as failed" }` (no envelope — the `leadId` was already promoted to `AnalyticalIdFinal`).

## API definition

_(link to swagger)_

## Decisions

1. **Resolved: `deviceId` is not reinstall-stable, which only matters pre-login.** Once `pingUsername` exists, retrieval goes through the JWT branch (Decision 9/16) and never looks at `deviceId` again — a reinstall post-login has no effect. The open case: a reinstall **during** anonymous pre-login onboarding (before any `pingUsername` link) presents a new `deviceId`, orphaning the previous anonymous `AnalyticalIdStaging` row and minting a second one — losing whatever pre-login MoEngage tracking had accumulated on the first. Pre-login continuity stays best-effort; not resolved further here.
2. **Open:** Decision 9 means `deviceId` and the JWT's `pingUsername` are never cross-checked against each other — `deviceId` is simply ignored whenever a JWT is present. Is silently ignoring a mismatched `deviceId` (e.g. a device already linked to a *different* `pingUsername` than the one in the JWT) acceptable, or should that specific combination be flagged/logged as a possible anomaly?
3. **Resolved: two physical tables — `AnalyticalIdStaging` and `AnalyticalIdFinal` — plus a read-only union view.** Motivation: owner onboarding fills in fields gradually (`deviceId` → `leadId` → `pingUsername` → `companyRim`), while a team member's row gets everything at once on creation. Splitting the model this way gives both paths the same complete-row shape.
   - **`AnalyticalIdStaging`** — owner-onboarding only, holds data collected before a company exists: `analyticalId` (PK), `deviceId`, `pingUsername`, `leadId`, `leadIdEncrypted`, the four consent fields, `status` (`IN_PROGRESS` | `ONBOARDING_FAILED`). Written by the no-JWT branch of `POST /v1/analytical-id`, `link-lead`, `link-ping-profile` — a row here never has `companyRim`, by definition.
   - **`AnalyticalIdFinal`** — the "real customer" table. `analyticalId` (PK), `companyRim`/`companyRimEncrypted` and `pingUsername` are **NOT NULL** — guaranteed present for every row regardless of how it got there. `deviceId`, `leadId`/`leadIdEncrypted`, `personalRim`/`personalRimEncrypted` stay nullable: populated for owner-origin rows (carried over at promotion, item 13), left `NULL` for team-member-origin rows (item 14).
   - **`AnalyticalIdLookup` (view)** — `SELECT ... FROM AnalyticalIdStaging UNION ALL SELECT ... FROM AnalyticalIdFinal`. Every *read* in this document (lookup by `deviceId`, `pingUsername`, or `leadId`) queries this view, never a table directly — a given key is never live in both tables at once, since promotion (item 13) is a single transaction that moves a row, not copies it. Only the staging-phase writes (the no-JWT branch of `POST /v1/analytical-id`, `link-lead`, `link-ping-profile`) and the final-phase writes (promotion, JWT-branch generation) target an underlying table directly.
4. **Resolved: `MoEngage customer_id = analyticalId`, and every Track User call uses `update_existing_only: false` (the default).** Per MoEngage's docs: "if the `customer_id` does not exist, a new user is created with the attributes or events" (Data API request body) — this holds for *any* Data API call, Track User or Track Event alike. This matters because the mobile app's own MoEngage SDK may fire an `identifyUser`/event call tied to `analyticalId` right after the anonymous `deviceId`-only generation step, asynchronously from this backend's own Track User calls — so there's no reliable way to know, from MoEngage's internal processing order, which call actually arrives first. `update_existing_only: false` is idempotent either way (creates if missing, updates if present), so it applies unconditionally to every Track User call in every diagram — no call in this document should ever pass `update_existing_only: true`.
5. **Scope of "all attributes" sent to MoEngage.** Confirm exactly which fields go in that call — just the consent fields shown (`leadId` itself is no longer sent, per item 6), or the full attribute set accumulated on the local analyticalId entry so far? Either way, apply the no-internal-identifiers rule in item 6 to whatever's added.
6. **Resolved: `leadId` and `ping-profile-name` never leave Customer Mgmt Service, encrypted or not.** They exist purely as local linkage keys in the Customer Mgmt Service DB — tying `analyticalId` ↔ `deviceId` ↔ `pingUsername` ↔ `leadId` together — and are never sent to MoEngage in any form, so no encryption is needed for them. `companyRim`/`personalRim` are the ones that do cross to the external vendor (via `link-company-details`, or the shared endpoint's JWT-branch generation per Decisions 17–18), so they still get reversible, deterministic symmetric encryption before being sent — not a one-way hash (a hash can't be decrypted even with a key). Same plaintext always → same ciphertext, so the value stays joinable/matchable, and an authorized actor elsewhere in the system can decrypt `companyRimEncrypted`/`personalRimEncrypted` back using the same key. `analyticalId` itself is the one identifier sent to MoEngage in the clear (as `customer_id`) — it exists specifically to be the external-facing analytics identifier, not an internal one.
7. **Key management & encryption mode.** Key held in Azure Key Vault. Plain AES-ECB or AES-CBC-with-fixed-IV give determinism but leak patterns; recommend **AES-SIV** (RFC 5297) or similar deterministic-authenticated-encryption mode instead. Also confirm: is the key fetched from Key Vault per call, or cached in-process with rotation handled separately? And which other service/actor is authorized to decrypt `companyRimEncrypted`/`personalRimEncrypted` when reading it back from MoEngage?
8. **Resolved: `ONBOARDING_FAILED` is a terminal marker on the `AnalyticalIdStaging` row — never promoted, never reaches `AnalyticalIdFinal`.** A failed onboarding is, by construction, always a Staging row — promotion can't happen without `companyRim`, and `onboarding-failed` is rejected (`409`) if the row has already been promoted (item 13). The row stays in Staging for audit, not deleted; only the MoEngage profile is hard-deleted (24h buffer, Delete Users API). Open: if the same `leadId` retries onboarding later, does it reuse this `ONBOARDING_FAILED` Staging row (re-activating it, re-creating the MoEngage profile), or does retry always mint a fresh `analyticalId` / Staging row?
9. **Resolved: `POST /v1/analytical-id` always takes `deviceId`; the JWT is the only optional part of the request.** Which of the two paths below runs depends solely on whether a JWT is present — `deviceId` itself is never used to pick the path, and in the JWT path it's stored but not looked up (never a combined check between the two).
   - **JWT provided** → extract `pingUsername` from the claim, look up `analyticalId` **by `pingUsername`**. Found → return it. Not found → generate directly into `AnalyticalIdFinal` (see Decision 17), since the JWT itself carries everything `AnalyticalIdFinal` requires.
   - **No JWT** → `deviceId` is the only identity available, so it drives the lookup. First check whether this `deviceId` is already linked to *any* `pingUsername`.
     - Already linked → **reject (`401`)**, forcing re-authentication, rather than minting a fresh anonymous `analyticalId` for an already-linked device.
     - Not linked (anonymous/new device) → look up `(deviceId, pingUsername = null)`: found → return it; not found → generate a new `analyticalId` with `pingUsername = null`, persist, return it.
   - JWT signature/expiry validation happens upstream at IPIM, before the request reaches Customer Mgmt Service — out of scope here; this service only reads the already-trusted claim.
   - The JWT branch can establish a `pingUsername` linkage on its own (Decision 17); the no-JWT branch can't — it stays device-first, pre-identity, owner-only onboarding, and `link-lead`/`link-ping-profile`/`link-company-details`/`onboarding-failed` (all under `/owner`) remain the only way a `pingUsername` linkage gets created on that side.
10. **Resolved: the team-member flow has no dedicated Customer Mgmt Service call — see Decision 18.** Entitlement Service (via the mobile app) creates the Ping Profile and owns its own local store — a second system of record for team-member data, separate from the Customer Mgmt Service DB — but never calls Customer Mgmt Service to do so. `analyticalId` creation happens entirely at first login (Decision 17/18).
    - **Resolved: the lookup/create key is `pingUsername` alone**, unique per `pingUsername` — confirmed by the shared endpoint's JWT branch (Decision 9/17), keyed off the JWT's `pingUsername` claim: one row per `pingUsername`, full stop.
    - **Resolved: `companyRim` reaches MoEngage once, on first creation only.** Same pattern as the owner flow (item 6): stays plain in `AnalyticalIdFinal`, gets deterministically encrypted (`companyRimEncrypted`), pushed via Track User with `customer_id = analyticalId` — only on the `isNew: true` path (Decision 17), not on a plain lookup hit. `pingUsername` itself is never sent to MoEngage — consistent with item 6.
11. **Resolved: encrypted columns are written eagerly, not computed on demand.** `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted` are computed once, at the same time the plain value is first persisted (`link-lead`, `link-company-details`, or the shared endpoint's JWT-branch generation — Decision 17), and stored alongside the plain column in the Customer Mgmt Service DB. Every later consumer — the Response payload envelope, the MoEngage Track User call — reads the stored ciphertext directly; nothing re-encrypts per read or per send. This still leaves Decision 7's "fetched per call vs. cached" question open, but narrows it specifically to key material used at write time, since read paths don't touch Key Vault at all.
12. **Proposed: cache the encryption key in-process, answering Decision 7's "per-call vs. cached" question for the write path.** Fetch from Key Vault happens once per Customer Mgmt Service instance (first write after cold start, or after cache expiry/invalidation), not on every `link-lead` / `link-company-details` / JWT-branch-generation write — all three diagrams show a cache-check note before the Key Vault call. Open sub-items, not yet designed:
    - **Refresh policy** — TTL-based background refresh vs. lazy re-fetch on next write after expiry; exact interval not yet chosen.
    - **Rotation safety** — if Key Vault rotates the key, anything encrypted under the old key becomes undecryptable once the cache moves to the new one. Proposal: tag each encrypted column with the Key Vault secret version used to produce it, so decryption fetches/matches that version rather than assuming "whatever's cached now." Not designed further here.
    - **Cache tier** — in-memory per instance is assumed sufficient at expected volume; a shared cache (Redis etc.) would only be needed if cold-start fetch storms against Key Vault become a measured problem.
13. **Resolved: promotion from `AnalyticalIdStaging` to `AnalyticalIdFinal` is a single transaction, triggered by `link-company-details`.** `INSERT INTO AnalyticalIdFinal (...)` carries over every column already known from the Staging row (`analyticalId` unchanged, `deviceId`, `pingUsername`, `leadId`/`leadIdEncrypted`) plus the newly-encrypted `companyRim`/`personalRim`, immediately followed by `DELETE FROM AnalyticalIdStaging WHERE analyticalId`, both inside one DB transaction — never a window where the row exists in neither or both tables.
    - **Idempotency, resolved**: if `link-company-details` is called again for a `leadId` already promoted (not found in Staging, found in Final), treat it as an idempotent repeat — return the existing `{ analyticalId, linked: true }` without re-encrypting, re-promoting, or re-pushing to MoEngage. Avoids a duplicate Track User call on retry.
    - **`onboarding-failed` after promotion — proposed, flagging for confirmation**: if Open Text calls `onboarding-failed` for a `leadId` that's already promoted (a race — the success path won concurrently with a stale failure signal), reject with `409` rather than silently no-opping or, worse, hard-deleting a now-real customer's MoEngage profile. Open: should this also raise an alert, since it means two systems disagree about whether onboarding succeeded?
14. **Resolved: a team member never gets a `personalRim`, by construction of the JWT itself.** The JWT's `personalRim` claim is empty/null for a team member (see the "JWT claims" note in the Introduction). `personalRim`/`personalRimEncrypted` stay `NULL` in `AnalyticalIdFinal` for that origin because there is structurally nothing to populate them with in the JWT-branch generation (Decision 17).
15. **Open, optional: `origin` discriminator column in `AnalyticalIdFinal`?** Not required for any functionality described so far — the NOT NULL columns already guarantee the same shape regardless of how a row got there — but an `origin` (`OWNER_PROMOTED` | `TEAM_MEMBER`) column would let audits/analytics distinguish the two without inferring it from which nullable columns happen to be populated. Proposed as nice-to-have, not blocking.
16. **Resolved: retrieval for a logged-in user is unified between owner and team member — one endpoint, `POST /v1/analytical-id { deviceId, [JWT] }`.** The JWT branch's logic (extract `pingUsername`, resolve via `AnalyticalIdLookup`, return or generate per Decision 17) is identical for both roles, since Decision 3's storage model gives a team member's row in `AnalyticalIdFinal` and a promoted owner's row in the same table the same shape — indistinguishable to this lookup.
    - The no-JWT branch stays owner/pre-login-onboarding specific; `/v1/analytical-id/owner/link-*` and `/v1/analytical-id/owner/onboarding-failed` remain genuinely owner-only steps — keeping `/owner` in their path usefully contrasts with the shared top-level retrieval call.
    - There is no separate team-member generation or retrieval call — see Decision 18.
17. **Resolved: the shared JWT branch generates directly into `AnalyticalIdFinal` when `pingUsername` isn't found — no `AnalyticalIdStaging` detour, no role distinction needed.** This is the sole creation path for a team member's `analyticalId`, and also covers any already-authenticated owner with no `analyticalId` yet. Since the JWT carries `pingUsername`, `companyRim`, and `personalRim` as claims (Introduction, "JWT claims"), the generated row satisfies `AnalyticalIdFinal`'s NOT NULL constraints (`companyRim`, `pingUsername`) immediately, using `encrypt()` + the cached Key Vault key (Decision 12) exactly like every other write path, then pushes `companyRimEncrypted`/`personalRimEncrypted` to MoEngage same as a normal creation (`201`, `isNew: true`).
    - No role claim is needed: a team member's generated row is simply shaped like any team-member row (`personalRim = NULL`, see item 14), so the same logic is correct for both roles without telling them apart. The row is also complete the moment it's created, so there's no indefinite "stuck" incomplete-row state to design around.
    - `deviceId`, if sent alongside the JWT, is stored too (nullable column, already supports this for owner-origin rows) — harmless either way, useful for audit.
18. **Resolved: there is no dedicated `POST /v1/analytical-id/team-member` generation call — team-member creation happens only via Decision 17's JWT-branch generation, at first login.** The JWT branch generates a complete `AnalyticalIdFinal` row for any authenticated role, so Entitlement Service has no reason to separately call Customer Mgmt Service at invite-acceptance time — that row would have nothing to be read by until first login anyway. Entitlement Service's own responsibilities (create Ping Profile, persist team member details in its own store) are unchanged.
    - **The timing is fine for team members.** The team member's `companyRimEncrypted` MoEngage profile appears at first login rather than at invite acceptance, but MoEngage profiles exist to profile *in-app behavior* — a team member has none to track before they ever open the app, so there's nothing lost by waiting for login.
    - **This is exactly why the owner side can't work the same way.** An owner's `analyticalId`/MoEngage profile must exist from the very start of the device-first, pre-login onboarding flow (the Get Analytical ID without JWT diagram) specifically *because* there's in-app behavior worth tracking during onboarding itself, before any JWT exists — matching the Feature description's "stable across the entire lifecycle, pre-login onboarding through authenticated use." Team members have no such pre-login phase at all, which is why their creation can be deferred to first login while an owner's can't.
    - **Per the MoEngage SDK behavior (Decision 4), this is mostly not a gap in practice.** The no-JWT generation step itself pushes nothing via this backend's Track User calls — the first one is `link-lead` — but the mobile app's own MoEngage SDK identifies the user with `analyticalId` as soon as it's returned, and any SDK-side event under that `customer_id` auto-creates the MoEngage profile per the docs cited in Decision 4. So a profile exists from the start in practice, created by the client SDK rather than this backend; the backend's role is only to enrich it with attributes once it has something to add (`link-lead` onward). Worth a one-line confirmation at the forum that this client-side identify-on-generation actually happens as assumed — it's a mobile-app behavior, not something this document specifies or controls.
19. **Resolved: promotion guards against `pingUsername` being unset.** `link-company-details` and `link-ping-profile` are called independently by two different external systems (Open Text and Onboarding Service respectively) — nothing enforces that `link-ping-profile` completes first, yet promotion (Decision 13) inserts into `AnalyticalIdFinal`, where `pingUsername` is **NOT NULL** (Decision 3). The promotion step checks `pingUsername IS NULL` on the Staging row first and rejects with `409` ("ping profile not yet linked") instead of attempting the insert. Open: is out-of-order arrival expected to happen in practice given how Open Text/Onboarding Service are sequenced upstream, or is this purely a defensive guard for a case that can't actually occur?
