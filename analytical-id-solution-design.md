# 1. Introduction

**Feature.** A unique **Analytical ID** per customer, stable across their entire lifecycle — from pre-login onboarding through authenticated use. Created once; later calls must return that same ID, never a new one.

Customer Management Service exposes a new endpoint that takes a **device ID** and decides whether to **emit** a new Analytical ID (device not seen before) or **return** the existing one.

**Device ID.** An app-installation identifier, not a persistent hardware ID — iOS `identifierForVendor` (resets if all vendor apps are deleted), or on Android/cross-platform a Firebase Installation ID / app-generated UUID (allocated fresh per install, not read from durable OS storage). Confirmed not cached: regenerated per install, so **uninstall + reinstall = new device ID**, conflicting with "stable for the whole lifecycle" — see Decisions.

**JWT claims — two shapes.** Once authenticated, the JWT (signature/expiry already validated upstream at IPIM) always carries `pingUsername` and a `role` claim; `companyRim`/`personalRim` depend on which of two shapes is in play (see Decision 33):
- **Onboarding-role JWT** (`role: ONBOARDING`) — issued at Ping profile creation (§2.6), before any company exists. Carries `pingUsername` only; no `companyRim`/`personalRim`.
- **Day-to-day-role JWT** (`role: OWNER` for a promoted owner, or the team-member equivalent) — issued once the BPMN process in §2.7 transforms the role. Carries `pingUsername`, `companyRim`, `personalRim` (`personalRim` empty/null for a team member).

A complete, NOT-NULL-satisfying `AnalyticalIdFinal` row can be minted straight from a day-to-day-role JWT alone, with no detour through `AnalyticalIdStaging`, whenever no `analyticalId` is linked yet for that `pingUsername` (see Decision 17) — this never applies to an onboarding-role JWT, which has no `companyRim` to mint with.

**MoEngage identifiers beyond `customer_id`.** Besides `customer_id` (= `analyticalId`), two additional values are configured as MoEngage [Identity Resolution](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) identifiers — not plain `attributes` — so MoEngage can recognize/match the same company or person independently of `analyticalId`. See Decision 20 for their construction and the two creation paths (`link-company-details` promotion, and the shared endpoint's JWT-branch generation) that send them.

**Profile attributes beyond identifiers: `firstName`/`email`.** The same two creation paths also push `firstName` (plain, mapped to MoEngage's own standard `u_fn` attribute) and `email` (encrypted, as a custom `emailEncrypted` attribute) — see Decision 23. At promotion these arrive as call parameters; in the JWT branch they're fetched from Entitlement Service by `companyRim`, filtered down to the entry matching the JWT's `pingUsername` — see Decision 24.

**Ownership.**

| Concern | Owner |
|---|---|
| Analytical ID generation & lookup decision | Customer Management Service |
| Device ID → Analytical ID persistence | Customer Management Service (SQL Server / Azure SQL) |
| Device ID generation & storage | Mobile Application |

# 2. Architecture

## 2.1 C2 diagram container diagram

_(TBD)_

## 2.2 Scenario coverage

Every scenario from `scenarios.md`, mapped to the `analyticalId` outcome it produces and the sequence diagram that addresses it.

| # | Scenario | `analyticalId` outcome | Section |
|---|---|---|---|
| 1 | Onboarding started, no entry for `deviceId` | `RETURN_NEW` | 2.3 |
| 2 | Onboarding started, entry with `deviceId` exists, not associated with `ping_username` | `RETURN_EXISTING` | 2.3 |
| 3 | Onboarding started, entry with `deviceId` exists, already associated with `ping_username` | `REJECTED` (`401` — caller must re-authenticate and retry via 2.4) | 2.3 |
| 4 | Onboarding user drops onboarding before `ping_username` creation, returns with a new `deviceId` | `RETURN_NEW` | 2.3 |
| 5 | Onboarding user logs in with credentials (onboarding already completed) | `RETURN_EXISTING` | 2.4 |
| 6 | Onboarding user logs in from a different `deviceId` (mismatch is expected/acceptable — Decision 2) | `RETURN_EXISTING` | 2.4 |
| 7a | Team member logs in for the first time (no entry yet for `pingUsername`) | `RETURN_NEW` | 2.4 (see also 2.9) |
| 7b | User (owner or team member) logs in again (entry already exists for `pingUsername`) | `RETURN_EXISTING` | 2.4 |
| 8 | Day-to-day-role JWT presented, record still in `AnalyticalIdStaging` (promotion race, §2.7 steps 4→6) | anomaly — error, contract TBD | 2.4 (see Decision 35) |
| 9 | Onboarding-role JWT presented, no `AnalyticalIdStaging` row found | anomaly — error, contract TBD | 2.4 (see Decision 35) |

**Assumptions flagged for confirmation:**
- Scenario 3 doesn't actually mint or return an `analyticalId` — the no-JWT endpoint rejects it outright (`401`) rather than returning `RETURN_NEW`/`RETURN_EXISTING`; the caller is expected to re-authenticate and retry through the JWT endpoint (2.4), which then resolves to `RETURN_EXISTING`.

### Data model: `AnalyticalIdStaging` vs `AnalyticalIdFinal`

Two physical tables back every diagram in this section — see Decision 3 for the full field list and NOT NULL rules. The ER diagram below shows both schemas side by side; the state diagram shows how a row moves between them — or, for a team member or edge-case owner, is created directly in `AnalyticalIdFinal` with no Staging detour at all (Decision 17).

::: mermaid
erDiagram
    AnalyticalIdStaging {
        string analyticalId PK
        string deviceId
        string pingUsername "nullable until link-ping-profile"
        string pingUsernameEncrypted "nullable"
        string leadId "nullable until link-lead"
        string leadIdEncrypted "nullable"
        string status "IN_PROGRESS or ONBOARDING_FAILED"
    }
    AnalyticalIdFinal {
        string analyticalId PK
        string companyRim "NOT NULL"
        string companyRimEncrypted "NOT NULL"
        string pingUsername "NOT NULL"
        string pingUsernameEncrypted "NOT NULL"
        string deviceId "nullable, null for team member"
        string leadId "nullable, null for team member"
        string leadIdEncrypted "nullable, null for team member"
        string personalRim "nullable, null for team member"
        string personalRimEncrypted "nullable, null for team member"
        string firstName "nullable pending Decision 24"
        string email "nullable pending Decision 24"
        string emailEncrypted "nullable pending Decision 24"
    }
    AnalyticalIdStaging ||--o| AnalyticalIdFinal : "promotion, Decision 13 (row moved, not copied)"
:::

::: mermaid
stateDiagram-v2
    [*] --> Staging_Anonymous: POST /v1/analytical-id, no JWT (2.3)
    Staging_Anonymous --> Staging_LeadLinked: link-lead (2.5)
    Staging_LeadLinked --> Staging_PingLinked: link-ping-profile (2.6)
    Staging_PingLinked --> Final: link-company-details (2.7) — promotion
    Staging_LeadLinked --> Staging_Failed: onboarding-failed (2.8)
    Staging_PingLinked --> Staging_Failed: onboarding-failed (2.8)
    [*] --> Final: JWT-branch generation, no Staging detour (Decision 17)
    Final --> [*]
    Staging_Failed --> [*]
:::

## 2.3 Sequence diagram — Get Analytical ID without JWT (pre-login onboarding init)

Draft of the decide-emit-or-return flow — error/race handling still open, see Decision 31.

`POST /v1/analytical-id` is a single endpoint; this section covers the call made before the caller is authenticated — `deviceId` only, no JWT yet. This is owner/pre-login-onboarding specific: `deviceId` is the only identity available, so it drives the lookup directly. Team members have no anonymous, device-first phase, so their client never makes this call — see "Get Analytical ID with JWT" directly below for the same endpoint called with a JWT. A successful call here is followed, once the caller later authenticates, by the three onboarding-linking diagrams further below.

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

## 2.4 Sequence diagram — Get Analytical ID with JWT (logged in)

The same `POST /v1/analytical-id` endpoint, called once the caller is authenticated — owner (onboarding-role or day-to-day-role JWT) or team member. `deviceId` is still sent (the client always has one) but only stored for audit. The lookup is routed by the JWT's `role` claim rather than blindly querying the Staging ∪ Final union view (see Decision 34): an onboarding-role JWT only ever resolves against `AnalyticalIdStaging`, a day-to-day-role JWT against `AnalyticalIdFinal` first, with `AnalyticalIdStaging` checked only as a fallback to distinguish a legitimate first-generation case from the promotion-race case covered by Decision 35. This call can happen any time after login — first team-member login, a returning owner mid-onboarding reopening the app, a returning owner post-promotion, and so on — independent of the onboarding-linking flow described in the sections below.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant ent as Entitlement Service
participant moe as MoEngage
participant kv as Azure Key Vault

front ->> backend: POST /v1/analytical-id { deviceId, JWT }<br>(logged in — owner or team member)

note over backend: JWT validity/signature already<br>checked upstream (IPIM) — not this service's concern

backend ->> backend: pingUsername, role, companyRim, personalRim<br>= extract claims from JWT (companyRim/personalRim absent when<br>role = ONBOARDING, personalRim empty for team member — see Decision 33)

alt role == ONBOARDING
    note over store: AnalyticalIdStaging only — an onboarding-role JWT<br>only exists once link-ping-profile wrote this row (see Decision 34)
    backend ->> store: lookup AnalyticalIdStaging by pingUsername
    alt found
        store -->> backend: analyticalId (Staging-shaped — companyRimEncrypted/<br>personalRimEncrypted null, status per Staging row)
        backend -->> front: 200 { analyticalId, isNew: false, status }
    else not found
        note over backend: anomaly — Ping profile exists in IDP but no<br>Staging row here — flag, don't silently 200 (see Decision 35)
        backend -->> front: error (contract TBD — see Decision 35)
    end
else role == OWNER or team-member (day-to-day)
    note over store: AnalyticalIdFinal first (see Decision 34)
    backend ->> store: lookup AnalyticalIdFinal by pingUsername
    alt found in Final
        store -->> backend: analyticalId
        backend -->> front: 200 { analyticalId, isNew: false }
    else not found in Final
        backend ->> store: lookup AnalyticalIdStaging by pingUsername
        alt found in Staging
            note over backend: anomaly — role already transformed to day-to-day<br>but promotion (link-company-details) hasn't run yet (see Decision 35).<br>Narrow window, mitigated but not eliminated by session<br>invalidation on role transform (see Decision 36)
            backend -->> front: error (contract TBD — see Decision 35)
        else not found anywhere
            note over backend: legitimate generate path — team member first login,<br>or edge-case owner with no analyticalId yet (see Decision 17)
            backend ->> backend: generate new analyticalId

            note over backend: sourcing firstName/email for the new profile — see Decision 24
            backend ->> ent: GET /v1/team-members?companyRim={companyRim}<br>(exact contract TBD)
            ent -->> backend: team members list
            backend ->> backend: find entry where pingUsername == JWT's pingUsername<br>→ firstName, email

            note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
            backend ->> kv: get encryption key
            kv -->> backend: key material
            backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key) if present<br>pingUsernameEncrypted = encrypt(pingUsername, key)<br>emailEncrypted = encrypt(email, key) [deterministic]
            backend ->> backend: companyPingIdentifier = companyRimEncrypted + "/" + pingUsernameEncrypted<br>companyPersonalIdentifier = companyRimEncrypted + "/" + personalRimEncrypted if personalRim present<br>(not stored — see Decision 20)

            backend ->> store: INSERT INTO AnalyticalIdFinal (pingUsername, pingUsernameEncrypted, deviceId,<br>companyRim, companyRimEncrypted, personalRim, personalRimEncrypted,<br>firstName, email, emailEncrypted, analyticalId)
            store -->> backend: ack

            backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { companyRimEncrypted, personalRimEncrypted,<br>companyPingIdentifier, companyPersonalIdentifier,<br>u_fn: firstName, emailEncrypted } }<br>(companyPersonalIdentifier omitted for a team member)
            moe -->> backend: 200 { status: "success" }

            backend -->> front: 201 { analyticalId, isNew: true }
        end
    end
end
:::

## 2.5 Sequence diagram — Linking leadId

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

## 2.6 Sequence diagram — Linking ping profile

Ping Profile creation: once the mobile app creates a Ping username, Onboarding Service links it to the `analyticalId`, giving the Staging row its `pingUsername`.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant ONB as Onboarding Service
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant kv as Azure Key Vault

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

    note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
    backend ->> kv: get encryption key
    kv -->> backend: key material
    backend ->> backend: pingUsernameEncrypted = encrypt("ping-profile-name", key)<br>[deterministic — see Decision 20]

    backend ->> store: update entry SET pingUsername = "ping-profile-name",<br>pingUsernameEncrypted WHERE analyticalId
    store -->> backend: ack

    backend -->> ONB: 200 { analyticalId, linked: true }
end
ONB -->> front : Step Response
:::

## 2.7 Sequence diagram — Linking company details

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
OT ->> backend : POST /v1/analytical-id/owner/link-company-details {leadId, companyRim, personalRim,<br>email, firstName, lastName, userRole, preferredLanguage,<br>licensingAuthorityName, subscriptionPlan, businessActivity, marketingConsent}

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
        backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key)<br>emailEncrypted = encrypt(email, key) [deterministic]
        backend ->> backend: companyPersonalIdentifier = companyRimEncrypted + "/" + personalRimEncrypted<br>companyPingIdentifier = companyRimEncrypted + "/" + pingUsernameEncrypted<br>(not stored — see Decision 20)

        note over backend,store: Promotion — single transaction
        backend ->> store: INSERT INTO AnalyticalIdFinal (analyticalId, deviceId,<br>pingUsername, pingUsernameEncrypted, leadId, leadIdEncrypted, companyRim,<br>companyRimEncrypted, personalRim, personalRimEncrypted,<br>firstName, lastName, email, emailEncrypted,<br>userRole, preferredLanguage, licensingAuthorityName,<br>subscriptionPlan, businessActivity, marketingConsent)
        backend ->> store: DELETE FROM AnalyticalIdStaging WHERE analyticalId
        store -->> backend: ack (promotion committed)

        backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { companyRimEncrypted, personalRimEncrypted,<br>companyPersonalIdentifier, companyPingIdentifier,<br>u_fn: firstName, u_ln: lastName, emailEncrypted,<br>userRole, preferredLanguage, licensingAuthorityName,<br>subscriptionPlan, businessActivity, marketingConsent } }
        moe -->> backend: 200 { status: "success" }

        backend -->> OT: 200 { analyticalId, linked: true }
    end
end
:::

## 2.8 Sequence diagram — Failed onboarding cleanup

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

## 2.9 Team member Analytical ID (no dedicated flow)

There is no `POST /v1/analytical-id/team-member` generation or retrieval call. Entitlement Service creates the Ping Profile and stores team member details in its own store at invite acceptance, without calling Customer Mgmt Service — there's nothing to establish there yet.

A team member's `analyticalId` is created the first time they log in, via the shared `POST /v1/analytical-id { [JWT] }` endpoint's JWT branch (Decision 17): `pingUsername` isn't found → generate directly into `AnalyticalIdFinal`, sourcing `firstName`/`email` from Entitlement Service (Decision 24) and pushing `companyRimEncrypted`/`companyPingIdentifier` only, never `companyPersonalIdentifier` (Decision 14/20) → `201`. Every later login is a plain hit → `200`. See Decisions 17/18 for why one generation path covers both roles.

## 2.10 Migrating existing customers — approach

A customer who predates this feature already has a MoEngage profile, keyed by whatever identifier Customer Mgmt Service used before `analyticalId` existed — `"company_rim:{companyRim}"` for every such customer confirmed so far (see § 5, item 27). Rather than a dedicated sequence diagram, the approach is a two-step **seed-then-switch** merge, reusing the two identifiers Decision 20 already activates (`companyPingIdentifier`, `companyPersonalIdentifier`):

1. **Seed** (one-time batch job, ahead of cutover — Decision 29): write `companyPingIdentifier`/`companyPersonalIdentifier` onto the customer's *old* MoEngage profile, addressed by its legacy `customer_id`. This resolves to a single existing profile, so MoEngage treats it as a plain attribute update — no merge evaluated yet.
2. **Switch** (no new code needed — reuses the already-designed push from Decision 17/20): the first time that customer's `analyticalId` profile is pushed (JWT-branch generation or `link-company-details` promotion), it carries the same identifier values. MoEngage's Cross-Profile Identifier Matching then fires automatically, merging the old profile's full history onto the new `analyticalId` profile — no dedicated migration API call on MoEngage's side.

See § 5 for the full rationale, the profile retention rules that decide which profile survives the merge, and the open Decisions (26–30).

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
  "pingUsernameEncrypted": "string | null",
  "companyRimEncrypted": "string | null",
  "personalRimEncrypted": "string | null",
  "firstName": "string | null",
  "emailEncrypted": "string | null",
  "status": "ACTIVE | ONBOARDING_FAILED"
}
```

- `analyticalId` — sent in the clear. It's the one identifier meant to be externally visible (same value used as `customer_id` in MoEngage).
- `leadIdEncrypted`, `pingUsernameEncrypted`, `companyRimEncrypted`, `personalRimEncrypted`, `emailEncrypted` — same deterministic symmetric encryption as the MoEngage payloads (Decisions 6–7), `null` until that linkage step has happened.
- `firstName` — the one profile value in this envelope that is **not** encrypted (Decision 23); it's returned in the same plain form sent to MoEngage's `u_fn`. **Stored eagerly**: encrypted at the moment the plain value is written (same `update`/`persist`/`INSERT` call — see the `link-lead`, `link-ping-profile`, `link-company-details`, and shared-endpoint JWT-branch generation diagrams), not recomputed per read or per MoEngage push. Responses and MoEngage calls both just read the already-encrypted column. One rule applies everywhere a value crosses *any* service boundary — external vendor or internal caller: the raw value lives only in the Customer Mgmt Service DB, every other party only ever sees the encrypted form. The two composite MoEngage identifiers (`companyPersonalIdentifier`, `companyPingIdentifier`, Decision 20) are **not** part of this envelope — they aren't stored columns at all, only built on demand at MoEngage-push time from the fields above.
- `isNew` / `linked` / `deleted` — the call-specific outcome flag, as shown in each sequence diagram.
- A field not yet linked is `null`, not omitted — so callers can distinguish "not known yet" from a response-shape error.
- `status` is **derived**, not a stored column read as-is: `AnalyticalIdStaging` has a real `status` column (`IN_PROGRESS` | `ONBOARDING_FAILED`, Decision 3), but `AnalyticalIdFinal` has none — a row there is implicitly active. The envelope reports `"ONBOARDING_FAILED"` only when the backing row is a Staging row with that status; otherwise `"ACTIVE"` is synthesized by the response layer itself, not read from any column.

**Resolved:** `pingUsernameEncrypted` joins the envelope alongside `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted`. Decision 6 previously kept `pingUsername` out of every external payload, encrypted or not; Decision 20 now sends `pingUsernameEncrypted` to MoEngage itself (inside `companyPingIdentifier`), so withholding it from internal callers here would be a tighter restriction than the one already relaxed for the external vendor. `leadId` and the raw (unencrypted) `pingUsername` still never leave Customer Mgmt Service in any form (Decision 6).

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
- JWT (required; claims used: `pingUsername`, `role`, `companyRim`, `personalRim` — the latter two are absent on an onboarding-role JWT and only present on a day-to-day-role JWT, `personalRim` empty for a team member — see Decision 33)

**Output**
- `200` / `201` — `analyticalId`, `isNew`. For a day-to-day-role JWT resolved against `AnalyticalIdFinal`: `companyRimEncrypted` and `pingUsernameEncrypted` are populated the moment `isNew: true` (freshly generated); `personalRimEncrypted` likewise, or `null` for a team member. `firstName`/`emailEncrypted` are also populated on `isNew: true`, sourced from an Entitlement Service lookup rather than the request itself (Decision 24). `leadIdEncrypted` is always `null` on this path — this call never carries a `leadId`. `status: "ACTIVE"` (an `AnalyticalIdFinal` row has no failed state). The MoEngage push on `isNew: true` also sends `companyPingIdentifier` always, `companyPersonalIdentifier` only when not a team member (Decision 20), and `u_fn`/`emailEncrypted` (Decision 23). For an onboarding-role JWT resolved against `AnalyticalIdStaging`: `companyRimEncrypted`/`personalRimEncrypted` are `null`, `isNew` is always `false`, and `status` reflects the Staging row's own status (`"ACTIVE"` or `"ONBOARDING_FAILED"`) — no MoEngage push happens on this path.
- error (contract TBD, see Decision 35) — either an onboarding-role JWT with no matching `AnalyticalIdStaging` row, or a day-to-day-role JWT whose row is still in `AnalyticalIdStaging` (promotion hasn't run yet). Neither case returns a plain `200`/`201`.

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
- `200` — `analyticalId`, `linked: true`. `pingUsernameEncrypted` is now populated (Decision 20); `leadIdEncrypted` carries over if already set by `link-lead`; `companyRimEncrypted`/`personalRimEncrypted` still `null`. `status: "ACTIVE"`. No MoEngage push happens on this call — `pingUsernameEncrypted` is only pushed later, at `link-company-details`.
- `404` — `{ error: "unknown deviceId" }` (no envelope).

### `POST /v1/analytical-id/owner/link-company-details`

**Input**
- `leadId` (string, required)
- `companyRim` (string, required)
- `personalRim` (string, optional)
- `email` (string, required)
- `firstName` (string, required)
- `lastName` (string, required)
- `userRole` (string, required — e.g. `OWNER`/`TEAM_MEMBER` plus a more specific application role where applicable)
- `preferredLanguage` (string, required — `English`/`Arabic`)
- `licensingAuthorityName` (string, required — e.g. Dubai Economy and Tourism, DMCC, IFZA)
- `subscriptionPlan` (string, required — per UP by CBD's configured plans, e.g. Basic/Plus/Premium)
- `businessActivity` (string, optional — "as available in the bank's records", see Decision 37)
- `marketingConsent` (string/boolean, required — latest aggregate consent status, distinct from the granular `emailMarketingConsent`/`mobileMarketingConsent` already captured at `link-lead`, see Decision 37)

**Output**
- `200` — `analyticalId`, `linked: true`, now with `companyRimEncrypted`/`personalRimEncrypted`/`emailEncrypted`/`firstName` populated (promotion to `AnalyticalIdFinal` just happened) and `leadIdEncrypted`/`pingUsernameEncrypted` carried over. `status: "ACTIVE"`. Returned unchanged on an idempotent repeat call for an already-promoted `leadId` (Decision 13). The MoEngage push on this call also sends `companyPersonalIdentifier`, `companyPingIdentifier` (Decision 20), `u_fn`/`emailEncrypted` (Decision 23), and `u_ln`/`userRole`/`preferredLanguage`/`licensingAuthorityName`/`subscriptionPlan`/`businessActivity`/`marketingConsent` (Decision 37).
- `404` — `{ error: "unknown leadId" }` (no envelope).
- `409` — `{ error: "ping profile not yet linked — cannot complete onboarding" }` (no envelope — `pingUsername` isn't set yet on the Staging row, see Decision 19).

### `POST /v1/analytical-id/owner/onboarding-failed`

**Input**
- `leadId` (string, required)

**Output**
- `200` — `analyticalId`, `deleted: true`. `status` becomes `"ONBOARDING_FAILED"` on the underlying Staging row (see Decision 8). Whether this response should also carry the full envelope, for consistency with the other calls above, is still open — see Decision 32.
- `404` — `{ error: "unknown leadId" }` (no envelope).
- `409` — `{ error: "already completed onboarding — cannot mark as failed" }` (no envelope — the `leadId` was already promoted to `AnalyticalIdFinal`).

## API definition

_(link to swagger)_

## Decisions

1. **Resolved: `deviceId` is not reinstall-stable, which only matters pre-login.** Once `pingUsername` exists, retrieval goes through the JWT branch (Decision 9/16) and never looks at `deviceId` again — a reinstall post-login has no effect. The open case: a reinstall **during** anonymous pre-login onboarding (before any `pingUsername` link) presents a new `deviceId`, orphaning the previous anonymous `AnalyticalIdStaging` row and minting a second one — losing whatever pre-login MoEngage tracking had accumulated on the first. Pre-login continuity stays best-effort; not resolved further here.
2. **Resolved: a mismatch between `deviceId` and the JWT's `pingUsername` is acceptable — no cross-check, flagging, or logging needed.** `deviceId` is only crucial during the initial, pre-login stages of onboarding (Decision 9's no-JWT branch), where it's the sole identity available before any `pingUsername` link exists. Once a JWT is present, `pingUsername` is authoritative for identity and lookup; `deviceId` is stored only for audit and is correctly ignored for matching purposes (Decision 9). A device already linked to a different `pingUsername` than the one in the JWT (e.g. a shared or re-sold device, or simply a reinstall post-login) is expected and not treated as an anomaly.
3. **Resolved: two physical tables — `AnalyticalIdStaging` and `AnalyticalIdFinal` — plus a read-only union view.** Motivation: owner onboarding fills in fields gradually (`deviceId` → `leadId` → `pingUsername` → `companyRim`), while a team member's row gets everything at once on creation. Splitting the model this way gives both paths the same complete-row shape.
   - **`AnalyticalIdStaging`** — owner-onboarding only, holds data collected before a company exists: `analyticalId` (PK), `deviceId`, `pingUsername`, `pingUsernameEncrypted`, `leadId`, `leadIdEncrypted`, the four consent fields, `status` (`IN_PROGRESS` | `ONBOARDING_FAILED`). Written by the no-JWT branch of `POST /v1/analytical-id`, `link-lead`, `link-ping-profile` — a row here never has `companyRim`, by definition. `pingUsernameEncrypted` is written by `link-ping-profile`, same transaction as the plain `pingUsername` (Decision 20).
   - **`AnalyticalIdFinal`** — the "real customer" table. `analyticalId` (PK), `companyRim`/`companyRimEncrypted` and `pingUsername`/`pingUsernameEncrypted` are **NOT NULL** — guaranteed present for every row regardless of how it got there. `deviceId`, `leadId`/`leadIdEncrypted`, `personalRim`/`personalRimEncrypted` stay nullable: populated for owner-origin rows (carried over at promotion, item 13), left `NULL` for team-member-origin rows (item 14). `firstName`/`email`/`emailEncrypted` (Decision 23/24) are intended NOT NULL under normal operation — both creation paths are expected to always supply them — but stay nullable pending Decision 24's open no-match question. `lastName`, `userRole`, `preferredLanguage`, `licensingAuthorityName`, `subscriptionPlan`, `businessActivity`, `marketingConsent` (Decision 37) are additional nullable columns, populated only at `link-company-details` promotion — not yet sourced for the JWT-branch generation path (team member / edge-case owner).
   - **`AnalyticalIdLookup` (view)** — `SELECT ... FROM AnalyticalIdStaging UNION ALL SELECT ... FROM AnalyticalIdFinal`. Every *read* in this document (lookup by `deviceId`, `pingUsername`, or `leadId`) queries this view, never a table directly — a given key is never live in both tables at once, since promotion (item 13) is a single transaction that moves a row, not copies it. Only the staging-phase writes (the no-JWT branch of `POST /v1/analytical-id`, `link-lead`, `link-ping-profile`) and the final-phase writes (promotion, JWT-branch generation) target an underlying table directly.
4. **Resolved: `MoEngage customer_id = analyticalId`, and every Track User call uses `update_existing_only: false` (the default).** Per MoEngage's docs: "if the `customer_id` does not exist, a new user is created with the attributes or events" (Data API request body) — this holds for *any* Data API call, Track User or Track Event alike. This matters because the mobile app's own MoEngage SDK may fire an `identifyUser`/event call tied to `analyticalId` right after the anonymous `deviceId`-only generation step, asynchronously from this backend's own Track User calls — so there's no reliable way to know, from MoEngage's internal processing order, which call actually arrives first. `update_existing_only: false` is idempotent either way (creates if missing, updates if present), so it applies unconditionally to every Track User call in every diagram — no call in this document should ever pass `update_existing_only: true`.
5. **Scope of "all attributes" sent to MoEngage.** Confirm exactly which fields go in that call — just the consent fields shown (`leadId` itself is no longer sent, per item 6), or the full attribute set accumulated on the local analyticalId entry so far? Either way, apply the no-internal-identifiers rule in item 6 to whatever's added.
6. **Resolved: `leadId` never leaves Customer Mgmt Service; `analyticalId` is the only identifier sent to MoEngage in the clear.** Every other value that crosses to MoEngage (`companyRim`, `personalRim`, `pingUsername`, `email`) goes encrypted with reversible, deterministic symmetric encryption, not a one-way hash — same plaintext always → same ciphertext, so each stays joinable/matchable, and an authorized actor can decrypt it back with the same key. `firstName` is the one exception in the other direction: Decision 23 sends it unencrypted, mapped to MoEngage's own standard `u_fn` attribute. See § 4 (Customer Model) for the complete field-by-field list of what's sent, in what form, and when.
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
11. **Resolved: encrypted columns are written eagerly, not computed on demand.** `leadIdEncrypted`, `pingUsernameEncrypted`, `companyRimEncrypted`, `personalRimEncrypted`, `emailEncrypted` are computed once, at the same time the plain value is first persisted (`link-lead`, `link-ping-profile`, `link-company-details`, or the shared endpoint's JWT-branch generation — Decision 17; `emailEncrypted` specifically only at the latter two, per Decision 23), and stored alongside the plain column in the Customer Mgmt Service DB. Every later consumer — the Response payload envelope, the MoEngage Track User call — reads the stored ciphertext directly; nothing re-encrypts per read or per send. This still leaves Decision 7's "fetched per call vs. cached" question open, but narrows it specifically to key material used at write time, since read paths don't touch Key Vault at all. The two composite MoEngage identifiers (`companyPersonalIdentifier`, `companyPingIdentifier`, Decision 20) are the one exception: they are *not* stored columns, only built on demand at MoEngage-push time by concatenating already-stored ciphertext.
12. **Proposed: cache the encryption key in-process, answering Decision 7's "per-call vs. cached" question for the write path.** Fetch from Key Vault happens once per Customer Mgmt Service instance (first write after cold start, or after cache expiry/invalidation), not on every `link-lead` / `link-ping-profile` / `link-company-details` / JWT-branch-generation write — all four diagrams show a cache-check note before the Key Vault call. Open sub-items, not yet designed:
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
20. **Resolved: two new MoEngage identifiers — `companyPersonalIdentifier` and `companyPingIdentifier` (names TBD, see item 21) — pair `companyRimEncrypted` with a second encrypted value, so MoEngage's own [Identity Resolution](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) feature can match/merge a profile on more than just `customer_id`.** These are not a separate API concept on MoEngage's side — any key configured as an **active identifier** for the workspace (**Settings > Data > Identity Resolution**, up to five per workspace) is sent exactly like any other key inside a Track User `attributes` object. Per the [Track User API](https://www.moengage.com/docs/api/user/track-user) reference, `customer_id` field description: *"If the User Identity Resolution feature is enabled in your workspace, the attribute parameters in the payload must contain at least one of the identifiers you have activated in your workspace."* Construction:
    - `companyPingIdentifier = companyRimEncrypted + "/" + pingUsernameEncrypted` — sent on **every** path that first pushes a MoEngage profile for a company/person: the promotion step (`link-company-details`) and the shared endpoint's JWT-branch generation (Decision 17), for both owner and team member alike.
    - `companyPersonalIdentifier = companyRimEncrypted + "/" + personalRimEncrypted` — sent on the same two paths, but **only when `personalRim` is present**: always true at the promotion step (an owner, by construction — `AnalyticalIdFinal` requires `personalRim` there); conditional in the JWT branch, since a team member's `personalRim` is `NULL` (Decision 14) — in that case `companyPersonalIdentifier` is omitted entirely from the MoEngage call, not sent as `null`.
    - Both identifiers are **computed on demand** at MoEngage-push time from the already-stored `companyRimEncrypted` / `personalRimEncrypted` / `pingUsernameEncrypted` columns (Decision 11); neither composite string is itself persisted anywhere.
    - This requires `pingUsername` to also be encrypted now — `pingUsernameEncrypted` joins the schema (Decision 3), the eager-write list (Decision 11/12), and the Response payload envelope; Decision 6 is updated accordingly (the raw `pingUsername`, like `leadId`, still never leaves Customer Mgmt Service — only its encrypted form does, and only inside this composite).
21. **Partly resolved: activating these two brand-new identifiers is safe; only their final names and the workspace's remaining identifier budget are still open.**
    - **Resolved:** activating a new identifier on a workspace that already has live profiles triggers a one-time background merge of any existing duplicate profiles that already share a value on that identifier at activation time. `companyPingIdentifier`/`companyPersonalIdentifier` are brand-new computed attributes — no profile has ever had a value for either before this feature ships — so that one-time merge finds nothing to do for them; it only matters for an identifier that already has historical data behind it. Activating both ahead of any of this document's other flows is safe.
    - **Open:** `companyPersonalIdentifier` / `companyPingIdentifier` (item 20) are still placeholder names, pending confirmation with whoever owns the MoEngage workspace configuration, and must be registered under **Settings > Data > Identity Resolution** within the workspace's five-identifier limit (confirm how many slots other integrations already use). Merges triggered from that point on are irreversible — review profile retention/merge rules on the same page before activating either identifier in production.
22. **Open, low risk: the `/` separator inside each composite identifier can itself appear in the ciphertext, depending on the final encryption/encoding chosen in Decision 7 (e.g. base64).** This doesn't threaten correctness — MoEngage only ever compares `companyPersonalIdentifier`/`companyPingIdentifier` for exact-match identity resolution, it never splits them back into their two parts — but worth noting so nobody later assumes either composite value can be reliably parsed back apart.
23. **Resolved: two more profile values — `firstName` (plain) and `email` (encrypted, as `emailEncrypted`) — join the MoEngage push at the same two creation paths as Decision 20's identifiers (`link-company-details` promotion, and the shared endpoint's JWT-branch generation).** `firstName` maps to MoEngage's own standard attribute, confirmed against MoEngage's [Standard User Properties](https://www.moengage.com/docs/user-guide/data/imports/overview-imports#standard-user-properties-for-reference) reference: key `u_fn`, "First Name", type String — sent in the clear, not encrypted, since it's a dashboard/personalization-facing standard field, not an internal linkage key like `leadId`/`pingUsername`. `email` is deliberately **not** mapped to MoEngage's standard `u_em` attribute, even though one exists (same reference: key `u_em`, type `string<email>`) — `u_em` expects a real, valid email address and drives MoEngage's own email-channel mechanics (hard-bounce/spam/unsubscribe tracking, per the [Data Export Glossary](https://www.moengage.com/docs/user-guide/data/exports/events/data-export-glossary#tracked-standard-attributes)), so a ciphertext value there would both fail that format expectation and silently corrupt those mechanics. `email` is instead encrypted the same way as `companyRim`/`personalRim`/`pingUsername` (same cached key, Decision 7/12) and sent as a plain custom attribute, `emailEncrypted`, joining the eager-write list of Decision 11.
    - At **promotion** (`link-company-details`), both arrive as new required input parameters on that call — `email` and `firstName` — supplied directly by Open Text.
    - At the **JWT-branch generation**, neither arrives as a request input at all — see Decision 24.
24. **Resolved: the JWT-branch generation path sources `firstName`/`email` from Entitlement Service, not from the request.** Before completing generation, Customer Mgmt Service calls Entitlement Service's team-members endpoint — `GET /v1/team-members?companyRim={companyRim}` (exact contract TBD, confirm with Entitlement Service) — passing the JWT's `companyRim` claim, and filters the returned list down to the entry whose `pingUsername` matches the JWT's own `pingUsername` claim; that entry's `firstName`/`email` are then carried through the rest of the flow exactly like the promotion path (Decision 23) — `email` encrypted into `emailEncrypted`, `firstName` kept plain, both persisted on the new `AnalyticalIdFinal` row and pushed to MoEngage (`u_fn`, `emailEncrypted`). Open:
    - **No-match handling.** What happens if no entry in Entitlement Service's response has a matching `pingUsername` (e.g. a race where Entitlement Service's own store hasn't caught up yet)? Not yet decided — options include rejecting the whole call (`4xx`) or proceeding with `firstName`/`email` left `NULL`, to be backfilled later. Until resolved, treat `firstName`/`email`/`emailEncrypted` on `AnalyticalIdFinal` as nullable (Decision 3), despite this item's normal-path assumption that they're always present.
    - **Owner coverage.** Confirm whether Entitlement Service's team-members list for a `companyRim` includes the company owner's own entry, not just invited team members (Decision 10 describes Entitlement Service's store as team-member-specific) — relevant only for the rare case where an owner reaches this JWT-branch generation path at all (Decision 17/18 normally expects an owner's row to already exist via promotion, with `firstName`/`email` already sourced there per Decision 23).
    - **Extra network call on the hot path.** This adds a synchronous Entitlement Service round-trip to every JWT-branch *generation* (the `isNew: true` case only, not every lookup). Confirm acceptable latency/availability coupling, and what this path should do if Entitlement Service itself is unreachable (fail the whole `POST /v1/analytical-id` call, or fall back to `firstName`/`email` = `NULL`?).
25. **Resolved: `firstName`/`emailEncrypted` stay in the Response payload envelope — unlike `pingUsername`, which Decision 6 once excluded from every external payload.** Consistent with the "every later consumer just reads the stored value" rule (Decision 11/20) already applied to `pingUsernameEncrypted`; the envelope in Response payload already reflects this.

# 4. Customer Model (MoEngage)

Every field this document ever pushes into a MoEngage customer profile, collected in one place. "Identity" marks the fields configured as MoEngage identifiers — `customer_id` itself, plus the two values activated under **Settings > Data > Identity Resolution** (Decision 20/21) — as opposed to plain `attributes`, which only describe the profile and are never matched/merged on.

| MoEngage field | Local source | Form sent | Identity | Populated at | Decision |
|---|---|---|---|---|---|
| `customer_id` | `analyticalId` (generated) | plain | **Yes** — base identifier, not part of the 5-identifier Identity Resolution budget | every push | 4, 6 |
| `companyPingIdentifier` | `companyRimEncrypted + "/" + pingUsernameEncrypted` (computed on demand) | encrypted composite | **Yes** — Identity Resolution identifier | `link-company-details` promotion; shared endpoint's JWT-branch generation (owner and team member) | 20, 21 |
| `companyPersonalIdentifier` | `companyRimEncrypted + "/" + personalRimEncrypted` (computed on demand) | encrypted composite | **Yes** — Identity Resolution identifier | same two paths, only when `personalRim` is present — **owner-only, by construction**: `personalRim` exists only for an owner who has completed onboarding (Decision 14); a team member's `personalRim` is always `NULL`, so this identifier is never set for a team member | 20, 21 |
| `companyRimEncrypted` | `companyRim` | encrypted (custom attribute) | No — only a component of `companyPingIdentifier`/`companyPersonalIdentifier` above, not itself registered as an identifier | `link-company-details` promotion; JWT-branch generation | 6, 7, 17 |
| `personalRimEncrypted` | `personalRim` | encrypted (custom attribute) | No | same two paths; `null`/omitted for a team member | 6, 7, 14 |
| `emailEncrypted` | `email` | encrypted (custom attribute) | No | `link-company-details` promotion; JWT-branch generation | 23 |
| `u_fn` | `firstName` | plain (MoEngage standard attribute) | No | same two paths | 23 |
| `u_ln` | `lastName` | plain (MoEngage standard attribute) | No | `link-company-details` promotion only | 37 |
| `userRole` | `userRole` (request param) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `preferredLanguage` | `preferredLanguage` (request param) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `licensingAuthorityName` | `licensingAuthorityName` (request param) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `subscriptionPlan` | `subscriptionPlan` (request param) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `businessActivity` | `businessActivity` (request param, nullable) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `marketingConsent` | `marketingConsent` (request param) | plain (custom attribute) | No | `link-company-details` promotion only | 37 |
| `emailMarketingConsent` / `emailMarketingConsentTimestamp` | consent fields from `link-lead` | plain (custom attributes) | No | `link-lead` | 5 |
| `mobileMarketingConsent` / `mobileMarketingConsentTimestamp` | consent fields from `link-lead` | plain (custom attributes) | No | `link-lead` | 5 |

**Never sent to MoEngage, in any form:** `leadId`, the raw `pingUsername`, `deviceId`. `pingUsernameEncrypted` is also never sent as its own standalone attribute — only as a component of `companyPingIdentifier` (Decision 6).

**Identity budget:** two of the workspace's five available Identity Resolution identifier slots (Decision 21) are spent by this document — `companyPingIdentifier` and `companyPersonalIdentifier` — leaving three free for anything else the workspace may need.

# 5. Migration of Existing Customers

Every customer who predates this feature already has a MoEngage profile under a different identifier — not `analyticalId`, since it didn't exist yet. This section covers connecting that existing profile's history to the new `analyticalId` profile, rather than starting each migrated customer's MoEngage history over. See § 2.10 for a summary of the seed-then-switch approach; this section covers the full rationale, the profile retention rules that decide the merge's outcome, and the Decisions behind it.

### Profile retention rules — which profile survives the merge

The Switch push's merge is not symmetric: MoEngage always designates one of the two merging profiles as the **retained** profile (keeps its `customer_id`, becomes the one everything lands on) and the other as the **merged** profile (its full event history and attributes transfer over, then it is deleted). Which one survives is controlled by the workspace's **Profile Retention Rules** — **Settings > Data > Identity Resolution > Merge settings** — evaluated in order:

1. **Rule 1 (optional, attribute-based, empty by default).** Pick any user property. If only one of the two profiles has a value for it, that profile is retained outright and Rule 2 is never consulted. If both profiles have a value for it — even the same value — Rule 1 ties and Rule 2 decides instead.
2. **Rule 2 (tiebreaker, default *Latest Last Seen*).** Whichever profile has the more recent "last seen" activity is retained.
3. **Attribute rules (up to five, independent of Rule 1/2).** Per-attribute merge behavior for specific custom attributes that should combine rather than have one side simply win or lose — e.g. *Sum of values* (used by LTV out of the box). Not relevant to any attribute this document pushes (§ 4) — none of them are configured to combine, so Rule 1/2 retention alone decides all of them.

The identifier that *triggers* this merge — `companyPingIdentifier`/`companyPersonalIdentifier` (Decision 20) — can never usefully serve as the Rule 1 attribute: both merging profiles share that exact value by definition (that's why they merged), so Rule 1 on it always ties and falls straight through to Rule 2.

**Worked example, using the Seed/Switch calls described in § 2.10:**

| | Old profile (Seed call) | New profile (Switch call) |
|---|---|---|
| `customer_id` | `"company_rim:{companyRim}"` | `analyticalId` |
| `companyPingIdentifier` / `companyPersonalIdentifier` | present (just written by Seed) | present (same value) — this is what triggers the merge |
| Other attributes (`emailEncrypted`, `u_fn`, consent fields, years of event history) | present | present — same values, just re-sent |
| Last seen | older — Seed runs once, ahead of cutover (Decision 29) | newer — Switch's push happens at/after cutover |

With no Rule 1 configured and the default Rule 2 (*Latest Last Seen*), the **Switch request wins**: its `customer_id` (`analyticalId`) becomes the surviving profile's identity, the old profile's full event history transfers onto it, and `"company_rim:{companyRim}"` is retired — exactly what Decision 28 assumes. This is also exactly the assumption Decision 30 flags as unverified: if the workspace's Merge settings were ever customized — a Rule 1 attribute added where the *old* profile happens to hold the only value, or the Rule 2 tiebreaker changed away from *Latest Last Seen* — the surviving profile could end up keyed by the legacy `company_rim:{companyRim}` id instead of `analyticalId`, silently breaking every later lookup/push in this document that assumes `analyticalId` is the live `customer_id`.

26. **Resolved: migration uses MoEngage's Cross-Profile Identifier Matching, not the Merge User API.** MoEngage's Merge User API (`merge_data: [{ merged_user, retained_user }]`) is explicitly documented as non-functional in a workspace with Identity Resolution enabled — and Identity Resolution is already this workspace's mechanism for `companyPingIdentifier`/`companyPersonalIdentifier` (Decision 20). The only merge path available is Identity Resolution's own Cross-Profile Identifier Matching: when two profiles share a value on any active identifier, MoEngage merges them automatically, with no separate API call.
27. **Resolved: the existing (pre-Analytical-ID) profile's `customer_id` is already known today — `"company_rim:{companyRim}"`.** This is already the identifier every other MoEngage-facing feature built on top of this customer uses to address them today — not an opaque or unknown legacy ID. So for every existing customer, Customer Mgmt Service already holds, today, the exact identity components (`companyRim`, and `personalRim`/`pingUsername`) needed to reconstruct that old profile's identity — without that customer needing to do anything new (log in, re-onboard, etc.) first.
28. **Resolved: migration mechanism is "seed, then switch" — two Track User calls, no new identifier slot.** Reuses the two identifiers Decision 20 already activates (`companyPingIdentifier`, `companyPersonalIdentifier`) — see § 2.10 for the approach summary:
    - **Seed** — one Track User call addressed by the customer's *old* `customer_id`, with `attributes` carrying the same `companyPingIdentifier`/`companyPersonalIdentifier` value that will later be computed for their `analyticalId` profile (same `companyRim`/`personalRim`/`pingUsername`, same deterministic encryption key as Decision 6/7/20). Because this call resolves to exactly one existing profile via `customer_id`, MoEngage treats it as a Partial Identifier Payload — a plain attribute update, no merge evaluated yet.
    - **Switch** — the Analytical ID draft's own, already-designed push (Decision 17/20): `customer_id: analyticalId`, same identifier values in `attributes`. This time the value already exists on the seeded old profile, so Cross-Profile Identifier Matching (Decision 26) fires automatically and merges the two profiles — no dedicated migration API call on MoEngage's side at all.
    - With the default profile retention tiebreaker (*Latest Last Seen*), the incoming Switch request — the most recent activity — wins: the old profile's full event history and attributes transfer onto the surviving profile, now keyed by `analyticalId`, and the old `customer_id` is retired.
    - This two-step pattern — create a profile without one of its identifiers, then attach that identifier's value in a later call — is MoEngage's own documented, intended way to build up a profile's identity over time (its SDK/API docs describe exactly this as the supported way to "add new identifiers as they become available"), not an edge case Seed/Switch is working against.
29. **Proposed: seed via a one-time batch job ahead of cutover, not inline per-request.** Backfill every pre-existing customer's old profile with `companyPingIdentifier`/`companyPersonalIdentifier` before any of them ever gets an `analyticalId` pushed — reading the same `companyRim`/`personalRim`/`pingUsername` data the existing legacy mapping already held in Customer Mgmt Service's own DB for pre-existing customers. Once seeded, Decision 17's JWT-branch generation and `link-company-details` need **zero extra code** — the merge happens automatically whenever that customer's `analyticalId` profile is first pushed, whenever that occurs. Rejected alternative: seeding inline on the customer's first post-migration request instead — doubles MoEngage calls on that hot path and adds a confirmed-`200` dependency between them, for no benefit over a one-time batch.
30. **Open — needs MoEngage/UAT validation before this is relied on in production:**
    - **Irreversibility.** Profile merges cannot be undone — test the full seed-then-switch sequence against a staging workspace with real seeded profiles before running it against production.
    - **Old `customer_id` format must hold for every migrating cohort**, not just the `first_funding` nudge feature confirmed in item 27 — needs confirming no older, pre-nudges integration ever used a different scheme for any existing customer.
    - **Timing between Seed and Switch — mostly settled.** Adding an identifier in one call and matching on it in a later call is MoEngage's own documented, intended usage pattern (Decision 28), not an edge case — so this isn't a question of *whether* it works. The one residual gap: no documented minimum propagation delay or synchronicity guarantee specifically for a Track User-triggered cross-profile merge (unlike the documented 48-hour window for a one-time *identifier-activation* merge) — treat Seed's `200` as a precondition for Switch, not fire-and-forget, until MoEngage confirms the exact timing.
    - **Workspace's actual profile retention tiebreaker.** Item 28 assumes the default (*Latest Last Seen*) is still in effect; if **Settings > Data > Identity Resolution > Merge settings** was customized, the surviving profile might not end up keyed by `analyticalId`.
    - **Team-member cohort has only one usable identifier.** `companyPersonalIdentifier` never exists for a team member (`personalRim` is always `NULL`, Decision 14), so their Seed call must use `companyPingIdentifier` alone — depending on their `pingUsername` already being known pre-migration (true for anyone who has already logged in at least once, Decision 10).
    - **Merge audit trail.** Confirm whether an equivalent to the identifier-activation merge report is available for merges triggered by Cross-Profile Identifier Matching, to verify every migrated customer actually merged before declaring migration complete.
    - **Rate limits specific to merge-triggering requests.** Confirm whether a request expected to trigger a profile merge has different rate/batching guidance than the standard Bulk Import/Track User limits in § 6 References.
31. **Open — carried over from § 2's "Get Analytical ID without JWT" diagram:** exact error/race handling for the decide-emit-or-return flow (e.g. two concurrent calls for the same new `deviceId`, both finding no existing row and racing to insert) is flagged on that diagram but not yet designed.
32. **Open — carried over from the `onboarding-failed` endpoint:** should its `200` response also carry the full Response payload envelope, for consistency with every other call in § Endpoints, instead of just `{ analyticalId, deleted: true }`? Not yet decided.
33. **Resolved: the JWT has two distinct shapes depending on role — refining Decision 9's "pingUsername, companyRim, personalRim" claim list, which only ever held for one of them.** An **onboarding-role JWT** (issued at Ping profile creation, §2.6, before any company exists) carries `pingUsername` only — no `companyRim`/`personalRim`, since the company doesn't exist yet. A **day-to-day-role JWT** (issued once the BPMN process in §2.7 transforms the role) carries `pingUsername`, `companyRim`, `personalRim` (`personalRim` empty for a team member) — this is the shape the Introduction and Decision 9 originally described. Both shapes also carry a `role` claim, which §2.4's lookup now reads to pick its branch (Decision 34). Open: confirm the exact claim name and its values (`ONBOARDING` / `OWNER` / team-member equivalent) with whoever owns IPIM's token issuance.
34. **Resolved: §2.4's lookup is routed by the JWT's `role` claim instead of querying the `AnalyticalIdLookup` union view blindly.** `role == ONBOARDING` → query `AnalyticalIdStaging` directly — an onboarding-role JWT only exists once `link-ping-profile` has already written that row (Decision 3), so Staging is the only table it can ever resolve against. `role` = day-to-day → query `AnalyticalIdFinal` first; fall back to `AnalyticalIdStaging` only if not found there, specifically to distinguish Decision 17's legitimate generate-path (team member first login, or the edge-case owner) from the promotion-race case in Decision 35. `AnalyticalIdLookup` (the union view, Decision 3) stays in use everywhere else in this document — §2.3's anonymous lookup, and the `leadId`/`deviceId` lookups in §2.5–2.8 — this change is scoped to §2.4 only.
35. **Open — two anomaly conditions surfaced by Decision 34's branching, and their error contract.** Both indicate a disagreement between IPIM's view of the user's role and Customer Mgmt Service's own data, rather than a normal lookup/generate outcome, and neither should be handled silently (returned as a plain `200`/`201` as if nothing were wrong):
    - **Onboarding-role JWT, no `AnalyticalIdStaging` row found.** `link-ping-profile` is a structural prerequisite for this JWT to exist at all, so a missing row means the record was lost, never written, or the claim/lookup is wrong.
    - **Day-to-day-role JWT, row still in `AnalyticalIdStaging`.** The role transform (§2.7, step 4) has already run, but the promotion step (`link-company-details`, §2.7 step 6) hasn't committed yet — a race between the two; see Decision 36 for why this window is considered narrow enough not to need a tolerance/grace-period mechanism.

    Not yet decided: the exact HTTP status/error body returned to the caller for either condition, and whether either should also trigger an alert/log beyond the API response — both systems disagreeing about onboarding state seems alert-worthy, in the same spirit as the `onboarding-failed`-after-promotion race already flagged as Open in Decision 13.
36. **Resolved: no tolerance/grace-period window is being designed for Decision 35's second condition (day-to-day-role JWT, row still in Staging).** The gap between the BPMN's role-transform step and its promotion step (§2.7, steps 4→6) is real but narrow, and is already indirectly mitigated by an existing, separate behavior: all active sessions are ended when the role is updated. This doesn't make the window exactly zero — a very fast re-authentication could in theory still land before promotion commits — but it changes the race from "any already-valid session can hit it" to "only a brand-new re-authentication racing the remaining BPMN steps can," which is accepted as narrow enough not to need a timestamp- or retry-based grace period.
37. **Resolved: seven new profile attributes join the MoEngage push at `link-company-details` (§2.7), used for segmentation/personalization rather than identity linkage — sent plain, matching the `firstName`/Decision 23 pattern, not encrypted like `companyRim`/`personalRim`/`pingUsername`/`email`.**
    - `lastName` → MoEngage standard attribute `u_ln` (Last Name), same treatment as `firstName`/`u_fn`.
    - `userRole` (Business Owner / Team Member, plus a more specific application role where applicable) → custom attribute, enables role-based segmentation.
    - `preferredLanguage` (English/Arabic) → custom attribute, drives campaign/push-notification language targeting.
    - `licensingAuthorityName` (e.g. Dubai Economy and Tourism, DMCC, IFZA) → custom attribute.
    - `subscriptionPlan` (Basic/Plus/Premium, per UP by CBD's configured plans) → custom attribute.
    - `businessActivity` (as available in the bank's records) → custom attribute; kept nullable, since the source phrasing ("as available") suggests it isn't always known.
    - `marketingConsent` (Yes/No, latest/aggregate status) → custom attribute. Distinct from the granular `emailMarketingConsent`/`mobileMarketingConsent` booleans already captured at `link-lead` (Decision 5/§2.5), which are unchanged. Open: whether this aggregate field should be derived from those two or is separately sourced — not yet confirmed.

    All seven are persisted as new nullable columns on `AnalyticalIdFinal` (Decision 3), written eagerly at the same `INSERT` that performs promotion (Decision 11's pattern), and added as new input parameters on `link-company-details` only — Open Text is expected to supply them from upstream systems (OPCRM/Phoenix/bank records) at the same point it already supplies `companyRim`/`personalRim`/`email`/`firstName`.

    **Deliberately excluded — deferred to a future lazy-creation path:** `Latest App Version` and `Latest SDK Version` are not added here. Both are mobile-app-session-derived values with no natural source in Open Text's company-creation BPMN; sourcing them is deferred to whichever mechanism ends up lazily creating/enriching a MoEngage profile for an already-onboarded customer (see §2.10's seed-then-switch migration, or a similar future lazy-enrichment path) — not yet designed.

    Open: whether these seven attributes should also join the Response payload envelope (§3) for consistency with `firstName`/`emailEncrypted` already being there, and whether any should extend to the JWT-branch generation path (team member / edge-case owner) — neither addressed here, since this item is scoped to `link-company-details` only, per request.

# 6. References

Official MoEngage documentation for every MoEngage-specific feature this document relies on:

- [Track User API](https://www.moengage.com/docs/api/user/track-user) — `POST /customer/{app_id}`, used for every profile create/update push in this document (Decisions 4, 11, 20, 23). Confirms `attributes` is also where Identity Resolution identifiers are passed, and that `customer_id` is optional once Identity Resolution is enabled.
- [Track Event API](https://www.moengage.com/docs/api/event/track-event) — `POST /event/{Workspace_ID}`, referenced alongside Track User in Decision 4 as the other Data API call sharing the same create-if-missing behavior.
- [Delete Users API](https://www.moengage.com/docs/api/user/delete-users) — `POST /customer/delete`, used in the Failed onboarding cleanup diagram and Decision 8 to hard-delete a MoEngage profile (24-hour buffer, confirmed in this doc).
- [Data Overview](https://www.moengage.com/docs/api/data/data-overview) — reserved keywords and general Data API ingestion behavior, backing the "if `customer_id` does not exist, a new user is created" rule cited in Decision 4.
- [Unified Identity (Identity Resolution)](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) — the feature behind `companyPersonalIdentifier`/`companyPingIdentifier` (Decision 20/21): up to five workspace-level identifiers, configured under **Settings > Data > Identity Resolution**, matched/merged on across every ingestion path; merges are irreversible.
- [Standard User Properties for Reference](https://www.moengage.com/docs/user-guide/data/imports/overview-imports#standard-user-properties-for-reference) — confirms the standard `u_fn` (First Name) and `u_em` (Email) attribute keys discussed in Decision 23.
- [Data Export Glossary — Tracked Standard Attributes](https://www.moengage.com/docs/user-guide/data/exports/events/data-export-glossary#tracked-standard-attributes) — documents `u_em`'s tie to hard-bounce/spam/unsubscribe tracking, the basis for Decision 23's choice to keep `emailEncrypted` off that standard field.
- [Cross-Profile Identifier Matching](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#cross-profile-identifier-matching) — the exact mechanism § 5 (Decision 26/28) relies on: a payload whose identifier values already belong to a different existing profile triggers an automatic, unrejected merge, with no priority order between identifiers.
- [Partial Identifier Payloads](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#partial-identifier-payloads) — confirms § 5's Seed call (Decision 28), addressed by the old `customer_id` alone, resolves to a single profile and is a plain attribute update — no merge is evaluated on that call by itself.
- [Step 2: Review Merge Rules](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#step-2-review-merge-rules) — profile retention rules and the default *Latest Last Seen* tiebreaker that Decision 28 relies on to make the Switch request's `analyticalId` the surviving `customer_id`.
- [Types of user merging in MoEngage](https://www.moengage.com/docs/api/user/merge-users#types-of-user-merging-in-moengage) — confirms the Merge User API "is not functional in workspaces where the Identity Resolution feature is enabled," the basis for Decision 26's choice of Cross-Profile Identifier Matching instead.
- [Identity Resolution for Existing Stores](https://www.moengage.com/docs/developer-guide/ecommerce-platforms/shopify/user-profile-management-with-shopify#identity-resolution-for-existing-stores) — documents the separate, one-time merge that fires on *activating* a new identifier ("existing users merge over 48 hours, while new users merge immediately"), distinct from the per-request Cross-Profile Identifier Matching § 5 relies on — the basis for Decision 30's open question on timing.
