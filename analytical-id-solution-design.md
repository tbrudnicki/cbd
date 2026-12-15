# 1. Introduction

**Feature.** A unique **Analytical ID** per customer, stable across their entire lifecycle — from pre-login onboarding through authenticated use. Created once; later calls must return that same ID, never a new one.

Customer Management Service exposes a new endpoint that takes a **device ID** and decides whether to **emit** a new Analytical ID (device not seen before) or **return** the existing one.

**Device ID.** An app-installation identifier, not a persistent hardware ID — iOS `identifierForVendor` (resets if all vendor apps are deleted), or on Android/cross-platform a Firebase Installation ID / app-generated UUID (allocated fresh per install, not read from durable OS storage). Confirmed not cached: regenerated per install, so **uninstall + reinstall = new device ID**, conflicting with "stable for the whole lifecycle" — see Decisions.

**JWT claims — two shapes.** Once authenticated, the JWT (signature/expiry already validated upstream at IPIM) always carries `pingUsername` and a `role` claim; `companyRim`/`personalRim` depend on which of two shapes is in play (see Decision 25):
- **Onboarding-role JWT** (`role: ONBOARDING`) — issued at Ping profile creation (§2.6), before any company exists. Carries `pingUsername` only; no `companyRim`/`personalRim`.
- **Day-to-day-role JWT** (`role: OWNER` for a promoted owner, or the team-member equivalent) — issued once the BPMN process in §2.7 transforms the role. Carries `pingUsername`, `companyRim`, `personalRim` (`personalRim` empty/null for a team member).

A new `AnalyticalId` row minted from a day-to-day-role JWT alone (no `analyticalId` linked yet for that `pingUsername`) starts at `status = BOOTSTRAP` like any other new row — `firstName`/`email`, and for an owner the Decision 28 business attributes, are filled in by async enrichment (§2.7) rather than at creation (see Decision 17/33). This never applies to an onboarding-role JWT, which has no `companyRim` to mint with.

**MoEngage identifiers beyond `customer_id`.** Besides `customer_id` (= `analyticalId`), two additional values are configured as MoEngage [Identity Resolution](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) identifiers — not plain `attributes` — so MoEngage can recognize/match the same company or person independently of `analyticalId`. See Decision 19 for their construction — sent only at async profile enrichment (§2.7) now, the single path every trigger (BOOTSTRAP-JWT, team-member generation, owner-edge-case generation) converges on (Decision 17/33).

**Profile attributes beyond identifiers: `firstName`/`email`.** The same async enrichment step also pushes `firstName` (plain, mapped to MoEngage's own standard `u_fn` attribute) and `email` (encrypted, as a custom `emailEncrypted` attribute) — see Decision 21. For an owner row (including an edge-case owner, Decision 28) they're pulled from OPCRM (Decision 29); for a team-member row they're fetched from Entitlement Service by `companyRim`, filtered down to the entry matching the row's `pingUsername` — see Decision 22. Neither arrives as a call parameter at creation time anymore — both are deferred to the worker.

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

Every scenario this feature needs to cover, mapped to the `analyticalId` outcome it produces and the sequence diagram that addresses it.

| # | Scenario | `analyticalId` outcome | Section |
|---|---|---|---|
| 1 | Onboarding started, no entry for `deviceId` | `RETURN_NEW` | 2.3 |
| 2 | Onboarding started, entry with `deviceId` exists, not associated with `ping_username` | `RETURN_EXISTING` | 2.3 |
| 3 | Onboarding started, entry with `deviceId` exists, already associated with `ping_username` | `REJECTED` (`401` — caller must re-authenticate and retry via 2.4) | 2.3 |
| 4 | Onboarding user drops onboarding before `ping_username` creation, returns with a new `deviceId` | `RETURN_NEW` | 2.3 |
| 5 | Onboarding user logs in with credentials (onboarding already completed) | `RETURN_EXISTING` | 2.4 |
| 6 | Onboarding user logs in from a different `deviceId` (mismatch is expected/acceptable — Decision 2) | `RETURN_EXISTING` | 2.4 |
| 7a | Team member logs in for the first time (no entry yet for `pingUsername`) | `RETURN_NEW` + lazy MoEngage customer + schedule async enrichment (Decision 17/33) | 2.4 (see also 2.9), 2.7 |
| 7b | User (owner or team member) logs in again (entry already exists for `pingUsername`) | `RETURN_EXISTING` | 2.4 |
| 8 | Day-to-day-role JWT presented, record found with `status = BOOTSTRAP` | `RETURN_EXISTING` + schedule async enrichment (normal path, not an anomaly — Decision 27/32) | 2.4, 2.7 |
| 9 | Onboarding-role JWT presented, no row found at all | anomaly — error, contract TBD | 2.4 (see Decision 27) |
| 10 | Day-to-day-role JWT presented, record found with `status = ONBOARDING_FAILED` | anomaly — error, contract TBD (two systems disagree) | 2.4 (see Decision 27) |
| 11 | Day-to-day-role JWT presented, owner with no row found at all (edge case — e.g. pre-existing customer) | `RETURN_NEW` + lazy MoEngage customer + schedule async enrichment (Decision 17/33) | 2.4, 2.7 |

**Assumptions flagged for confirmation:**
- Scenario 3 doesn't actually mint or return an `analyticalId` — the no-JWT endpoint rejects it outright (`401`) rather than returning `RETURN_NEW`/`RETURN_EXISTING`; the caller is expected to re-authenticate and retry through the JWT endpoint (2.4), which then resolves to `RETURN_EXISTING`.

### Data model: `AnalyticalId`

A single physical table backs every diagram in this section — see Decision 3/30 for the full field list, the `status` column, and the CHECK constraint that restores a completeness guarantee without a second table. The ER diagram below shows the schema; the state diagram shows how a row's `status` moves between `BOOTSTRAP`, `COMPLETE`, and `ONBOARDING_FAILED` — every row starts at `BOOTSTRAP`, including a team member's or an edge-case owner's, with async enrichment (§2.7) the only path to `COMPLETE` (Decision 17/33).

::: mermaid
erDiagram
    AnalyticalId {
        string analyticalId PK
        string deviceId "nullable"
        string pingUsername "nullable until link-ping-profile"
        string pingUsernameEncrypted "nullable"
        string leadId "nullable until link-lead"
        string leadIdEncrypted "nullable"
        string companyRim "nullable until enrichment, required if status = COMPLETE"
        string companyRimEncrypted "nullable until enrichment, required if status = COMPLETE"
        string personalRim "nullable, null for team member"
        string personalRimEncrypted "nullable, null for team member"
        string firstName "nullable until enrichment"
        string lastName "nullable until enrichment"
        string email "nullable until enrichment"
        string emailEncrypted "nullable until enrichment"
        string userRole "nullable until enrichment"
        string preferredLanguage "nullable until enrichment"
        string licensingAuthorityName "nullable until enrichment"
        string subscriptionPlan "nullable until enrichment"
        string businessActivity "nullable until enrichment"
        string emailMarketingConsent "nullable until enrichment"
        string emailMarketingConsentApprovalTime "nullable until enrichment"
        string phoneMarketingConsent "nullable until enrichment"
        string phoneMarketingConsentApprovalTime "nullable until enrichment"
        string status "BOOTSTRAP or COMPLETE or ONBOARDING_FAILED"
    }
:::

::: mermaid
stateDiagram-v2
    [*] --> Bootstrap_Anonymous: POST /v1/analytical-id, no JWT (2.3)
    Bootstrap_Anonymous --> Bootstrap_LeadLinked: link-lead (2.5)
    Bootstrap_LeadLinked --> Bootstrap_PingLinked: link-ping-profile (2.6)
    Bootstrap_PingLinked --> Complete: async enrichment (2.7),<br>triggered by a day-to-day-role JWT (2.4)
    Bootstrap_LeadLinked --> Failed: onboarding-failed (2.8)
    Bootstrap_PingLinked --> Failed: onboarding-failed (2.8)
    [*] --> Bootstrap_New: JWT-branch generation (2.4) —<br>team member first login, or edge-case owner<br>with no row at all (Decision 17)
    Bootstrap_New --> Complete: async enrichment (2.7)
    Complete --> [*]
    Failed --> [*]
:::

## 2.3 Sequence diagram — Get Analytical ID without JWT (pre-login onboarding init)

Draft of the decide-emit-or-return flow — error/race handling still open, see Decision 23.

`POST /v1/analytical-id` is a single endpoint; this section covers the call made before the caller is authenticated — `deviceId` only, no JWT yet. This is owner/pre-login-onboarding specific: `deviceId` is the only identity available, so it drives the lookup directly. Team members have no anonymous, device-first phase, so their client never makes this call — see "Get Analytical ID with JWT" directly below for the same endpoint called with a JWT. A successful call here is followed, once the caller later authenticates, by the three onboarding-linking diagrams further below.

::: mermaid
sequenceDiagram
autonumber
participant front as UP By CBD
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB

front ->> backend: POST /v1/analytical-id { deviceId }<br>(no JWT — pre-login, owner-only onboarding init)

note over store: single AnalyticalId table (see Decision 3)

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
        backend ->> store: persist (deviceId, pingUsername = null,<br>analyticalId, status = 'BOOTSTRAP')
        store -->> backend: ack
        backend -->> front: 201 { analyticalId, isNew: true }
    end
end
:::

## 2.4 Sequence diagram — Get Analytical ID with JWT (logged in)

The same `POST /v1/analytical-id` endpoint, called once the caller is authenticated — owner (onboarding-role or day-to-day-role JWT) or team member. `deviceId` is still sent (the client always has one) but only stored for audit. The lookup is routed by the JWT's `role` claim against the single `AnalyticalId` table (see Decision 26): an onboarding-role JWT always resolves against a `status = BOOTSTRAP` row — `link-ping-profile` is a structural prerequisite for this JWT to exist at all. A day-to-day-role JWT resolves against the same table regardless of status: `status = COMPLETE` is a plain hit; `status = BOOTSTRAP` means the row exists but hasn't been enriched yet, which schedules async enrichment (§2.7) rather than erroring — this is the normal trigger for enrichment, not an anomaly (Decision 27/32). No row at all for a day-to-day-role JWT (team member first login, or an edge-case owner — e.g. a pre-existing customer — with no row yet) generates one at `status = BOOTSTRAP`, lazily creates the MoEngage customer, and schedules the same async enrichment (Decision 17/33) rather than populating everything synchronously. This call can happen any time after login — first team-member login, a returning owner mid-onboarding reopening the app, a returning owner whose company was just created, and so on — independent of the onboarding-linking flow described in the sections below.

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

backend ->> backend: pingUsername, role, companyRim, personalRim<br>= extract claims from JWT (companyRim/personalRim absent when<br>role = ONBOARDING, personalRim empty for team member — see Decision 25)

backend ->> store: lookup AnalyticalId by pingUsername

alt role == ONBOARDING
    alt found
        store -->> backend: analyticalId, status (always BOOTSTRAP here)
        backend -->> front: 200 { analyticalId, isNew: false, status }
    else not found
        note over backend: anomaly — Ping profile exists in IDP but no<br>row here at all — flag, don't silently 200 (see Decision 27)
        backend -->> front: error (contract TBD — see Decision 27)
    end
else role == OWNER or team-member (day-to-day)
    alt found, status == COMPLETE
        store -->> backend: analyticalId
        backend -->> front: 200 { analyticalId, isNew: false }
    else found, status == BOOTSTRAP
        store -->> backend: analyticalId
        note over backend: normal enrichment trigger, not an anomaly (see Decision 27/32)
        backend ->> store: SELECT 1 FROM EnrichmentWorkItem<br>WHERE analyticalId AND status IN ('PENDING', 'IN_PROGRESS')
        store -->> backend: existing item? yes/no
        alt no pending/in-progress item exists
            backend ->> store: INSERT INTO EnrichmentWorkItem (analyticalId, status = 'PENDING')<br>— picked up by scheduled worker (§2.7, Decision 33)
            store -->> backend: ack
        else already queued
            note over backend: skip — enrichment for this analyticalId<br>is already pending or in progress (Decision 33)
        end
        backend -->> front: 200 { analyticalId, isNew: false, status }
    else found, status == ONBOARDING_FAILED
        note over backend: anomaly — role already transformed to day-to-day,<br>but our own record says onboarding failed — two systems<br>disagree (see Decision 27)
        backend -->> front: error (contract TBD — see Decision 27)
    else not found
        note over backend: generate now, enrich asynchronously — team member first login,<br>or edge-case owner with no analyticalId yet (see Decision 17/33)
        backend ->> backend: generate new analyticalId

        note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
        backend ->> kv: get encryption key
        kv -->> backend: key material
        backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key) if present<br>pingUsernameEncrypted = encrypt(pingUsername, key)

        backend ->> store: INSERT INTO AnalyticalId (pingUsername, pingUsernameEncrypted, deviceId,<br>companyRim, companyRimEncrypted, personalRim, personalRimEncrypted,<br>analyticalId, status = 'BOOTSTRAP')
        store -->> backend: ack

        backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId }<br>(lazy profile — no attributes yet, filled in by enrichment)
        moe -->> backend: 200 { status: "success" }

        backend ->> store: INSERT INTO EnrichmentWorkItem (analyticalId, status = 'PENDING')<br>— picked up later by the scheduled worker (§2.7, Decision 33)
        store -->> backend: ack

        backend -->> front: 201 { analyticalId, isNew: true }
    end
end
:::

## 2.5 Sequence diagram — Linking leadId

Phone number verification during onboarding: once OTP is validated and a lead is created in OPCRM, Onboarding Service links that `leadId` to the `analyticalId` already established in the previous section. Marketing consent is captured in OPCRM at lead creation and is no longer pushed from here — the async enrichment worker (§2.7) pulls the latest consent status from OPCRM later (Decision 31).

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
ONB ->> backend : POST /v1/analytical-id/owner/link-lead { deviceId, leadID }

note over store: single AnalyticalId table (see Decision 3)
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

    backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { leadIdEncrypted } }<br>(for BI/analytics correlation — see Decision 31)
    moe -->> backend: 200 { status: "success" }

    backend -->> ONB: 200 { analyticalId, linked: true }
end
ONB -->> front : Step Response
:::

## 2.6 Sequence diagram — Linking ping profile

Ping Profile creation: once the mobile app creates a Ping username, Onboarding Service links it to the `analyticalId`, setting the row's `pingUsername` while it's still `status = BOOTSTRAP`.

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

note over store: single AnalyticalId table (see Decision 3)
backend ->> store: lookup analyticalId by deviceId

alt deviceId not found
    store -->> backend: no mapping
    backend -->> ONB: 404 { error: "unknown deviceId" }
else deviceId found
    store -->> backend: analyticalId

    note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
    backend ->> kv: get encryption key
    kv -->> backend: key material
    backend ->> backend: pingUsernameEncrypted = encrypt("ping-profile-name", key)<br>[deterministic — see Decision 19]

    backend ->> store: update entry SET pingUsername = "ping-profile-name",<br>pingUsernameEncrypted WHERE analyticalId
    store -->> backend: ack

    backend -->> ONB: 200 { analyticalId, linked: true }
end
ONB -->> front : Step Response
:::

## 2.7 Sequence diagram — Async profile enrichment (owner & team member)

Company data no longer reaches Customer Mgmt Service via an explicit call from Open Text — this supersedes the old `link-company-details` endpoint entirely (Decision 29). Open Text's BPMN still creates the company and transforms the Ping role from `ONBOARDING` to `OWNER` on its own side, with no call into this service at all — not shown in this diagram, since it's no longer this flow's trigger (see §2.6/§2.4 for how a day-to-day-role JWT shows up afterward).

Three triggers write a row into a dedicated `EnrichmentWorkItem` table, rather than pushing a message directly to a worker (Decision 33):
1. §2.4's own detection, at any later `POST /v1/analytical-id` call, that a day-to-day-role JWT is pointing at a row whose `status` is still `BOOTSTRAP`. Since the same row can be hit by repeated/concurrent calls (multiple devices, retries, a slow worker not yet done), this trigger first checks for an existing `PENDING`/`IN_PROGRESS` item for that `analyticalId` and only inserts if none exists (Decision 33).
2. §2.4 generating a brand-new row for an edge-case owner (day-to-day JWT, no row at all). No dedup check needed here — the row, and therefore any work item for it, cannot already exist.
3. §2.4 generating a brand-new row for a team member's first login. Same as above — no dedup check needed.

On each scheduled run, Customer Mgmt Service selects every `PENDING` item, then processes them sequentially, one at a time: claim that one item by flipping it to `IN_PROGRESS`, look up the row, make the enrichment calls below to source the rest of the profile, encrypt and persist what it found, push the completed profile to MoEngage, and mark the work item `DONE` — then move to the next item. There's no bulk claim step; each item is claimed immediately before it's processed, not all at once up front. There's no separate worker service — this is a Spring `@Scheduled` job running inside Customer Mgmt Service itself, reusing the same DB connection, Key Vault cache (Decision 12), and MoEngage client as every other flow in this document; "enrichment worker" elsewhere in this document names that scheduled job, not a different deployable.

**The enrichment calls, resolved (Decision 29):**
- **OPCRM** — consent lookup by `companyRim`: `EmailMarketingConsent`/`EmailMarketingConsentApprovalTime`, `PhoneMarketingConsent`/`PhoneMarketingConsentApprovalTime`.
- **Middleware** — `GET /PartyInq {companyRim}`: `LicensingAuthority` → `licensingAuthorityName`, `BusinessActivity` → `businessActivity`.
- **Middleware**, a second call — `GET /PartyInq {personalRim}`, only when `personalRim` is present (an owner row, normal-funnel or edge-case alike): `PreferredLanguage` → `preferredLanguage`. Skipped for a team member, whose `personalRim` is always `NULL` (Decision 14) — `preferredLanguage` simply stays `NULL` for them.
- **Casa Service** — `getCurrentSubscriptionPlan({companyRim})` → `subscriptionPlan`.
- **Entitlement Service** — `getTeamMembers({companyRim})`, filtered to the entry whose `pingUsername` matches the row's own: `FirstName`, `LastName`, `Email`, `Role` → `userRole` (Decision 22). Called the same way for every row, owner or team member alike — Entitlement Service's team-members list does include the owner's own entry, resolving Decision 22's old "owner coverage" open question.

Every call above is keyed by `companyRim`/`personalRim`, both already on the row from the moment it's created (Decision 17) — no call needs `leadId`. Company-level data (`licensingAuthorityName`, `businessActivity`, `subscriptionPlan`, the four consent fields) is sourced the same way regardless of role, so it now reaches a team-member row too, not just an owner's — see Decision 28's updated scope. Only `preferredLanguage` stays owner-only, since it's the one call gated on `personalRim`. OPCRM/Middleware/Casa/Entitlement Service data is guaranteed ready by the time this runs regardless of which trigger fired, since Open Text updates all of them as part of company creation, before transforming the Ping role (Decision 29).

::: mermaid
sequenceDiagram
autonumber
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant opcrm as OPCRM
participant middleware as Middleware
participant casa as Casa Service
participant ent as Entitlement Service
participant moe as MoEngage
participant kv as Azure Key Vault

note over backend,store: triggers write a row here (Decision 33) — day-to-day JWT<br>on a BOOTSTRAP row, new owner-edge-case row, or new team-member row (all §2.4)
backend ->> store: INSERT INTO EnrichmentWorkItem (analyticalId, status = 'PENDING')

note over backend: Spring @Scheduled job, running inside Customer Mgmt Service<br>— no separate worker service
loop scheduled run
    backend ->> store: SELECT id, analyticalId FROM EnrichmentWorkItem WHERE status = 'PENDING'
    store -->> backend: pending items [{ id, analyticalId }, …]

    loop for each pending item, one at a time
        backend ->> store: UPDATE EnrichmentWorkItem SET status = 'IN_PROGRESS'<br>WHERE id (locking TBD, see Decision 33)
        store -->> backend: ack

        backend ->> store: lookup AnalyticalId by analyticalId
        store -->> backend: row (companyRim, personalRim, pingUsername, …)

        backend ->> opcrm: GET marketing consent by companyRim<br>(exact contract TBD — see Decision 29)
        opcrm -->> backend: EmailMarketingConsent, EmailMarketingConsentApprovalTime,<br>PhoneMarketingConsent, PhoneMarketingConsentApprovalTime

        backend ->> middleware: GET /PartyInq {companyRim}<br>(exact contract TBD — see Decision 29)
        middleware -->> backend: LicensingAuthority, BusinessActivity

        alt personalRim present — owner (normal-funnel or edge-case)
            backend ->> middleware: GET /PartyInq {personalRim}<br>(exact contract TBD — see Decision 29)
            middleware -->> backend: PreferredLanguage
        end

        backend ->> casa: GET getCurrentSubscriptionPlan {companyRim}<br>(exact contract TBD — see Decision 29)
        casa -->> backend: subscriptionPlan

        backend ->> ent: GET getTeamMembers {companyRim}<br>(exact contract TBD — see Decision 22/29)
        ent -->> backend: team members list
        backend ->> backend: find entry where pingUsername matches row's pingUsername<br>→ firstName, lastName, email, role

        note over backend: encryption key cached in-process since first fetch<br>(see Decision 12) — Key Vault call only on cache miss
        backend ->> kv: get encryption key
        kv -->> backend: key material
        backend ->> backend: companyRimEncrypted = encrypt(companyRim, key)<br>personalRimEncrypted = encrypt(personalRim, key) if present<br>emailEncrypted = encrypt(email, key) [deterministic]
        backend ->> backend: companyPingIdentifier = companyRimEncrypted + "/" + pingUsernameEncrypted<br>companyPersonalIdentifier = companyRimEncrypted + "/" + personalRimEncrypted if personalRim present<br>(not stored — see Decision 19)

        note over backend,store: single UPDATE — see Decision 13<br>(team member: preferredLanguage stays NULL — see Decision 28)
        backend ->> store: UPDATE AnalyticalId SET companyRim, companyRimEncrypted,<br>personalRim, personalRimEncrypted, firstName, lastName, email, emailEncrypted,<br>userRole, preferredLanguage, licensingAuthorityName, subscriptionPlan, businessActivity,<br>emailMarketingConsent, emailMarketingConsentApprovalTime,<br>phoneMarketingConsent, phoneMarketingConsentApprovalTime,<br>status = 'COMPLETE'<br>WHERE analyticalId
        store -->> backend: ack (enrichment committed)

        backend ->> moe: POST /customer/{app_id} { type: "customer",<br>customer_id: analyticalId,<br>attributes: { companyRimEncrypted, personalRimEncrypted,<br>companyPersonalIdentifier, companyPingIdentifier,<br>u_fn: firstName, u_ln: lastName, emailEncrypted,<br>userRole, licensingAuthorityName, subscriptionPlan, businessActivity,<br>emailMarketingConsent, emailMarketingConsentApprovalTime,<br>phoneMarketingConsent, phoneMarketingConsentApprovalTime,<br>preferredLanguage } }<br>(team member: companyPersonalIdentifier and preferredLanguage<br>omitted — see Decision 28)
        moe -->> backend: 200 { status: "success" }

        backend ->> store: UPDATE EnrichmentWorkItem SET status = 'DONE' WHERE id
        store -->> backend: ack
    end
end
:::

## 2.8 Sequence diagram — Failed onboarding cleanup

Draft of the cleanup flow: when onboarding fails after a lead already exists, Open Text notifies Customer Mgmt Service by `leadId`. The local analyticalId entry is marked failed (not deleted, for audit); the MoEngage profile is hard-deleted via the Delete Users API. Only valid while the row is still `status = BOOTSTRAP` — a `COMPLETE` row can no longer be marked failed (see Decision 3/13).

::: mermaid
sequenceDiagram
autonumber
participant OT as Open Text
participant backend as Customer Mgmt Service
participant store as Customer Mgmt Service DB
participant moe as MoEngage

OT ->> backend: POST /v1/analytical-id/owner/onboarding-failed { leadId }

note over store: single AnalyticalId table — ONBOARDING_FAILED only valid<br>while status = BOOTSTRAP (see Decision 3/13)
backend ->> store: lookup AnalyticalId entry by leadId

alt not found
    store -->> backend: no mapping
    backend -->> OT: 404 { error: "unknown leadId" }
else found, status == COMPLETE
    store -->> backend: analyticalId
    backend -->> OT: 409 { error: "already completed onboarding — cannot mark as failed" }
else found, status == BOOTSTRAP
    store -->> backend: analyticalId

    backend ->> store: UPDATE AnalyticalId SET status = 'ONBOARDING_FAILED' WHERE analyticalId
    store -->> backend: ack

    backend ->> moe: POST /customer/delete?app_id={app_id} { identity_type: "customer_id",<br>identity_value: analyticalId }
    moe -->> backend: 200 { status: "success" }

    backend -->> OT: 200 { analyticalId, deleted: true }
end
:::

## 2.9 Team member Analytical ID (no dedicated flow)

There is no `POST /v1/analytical-id/team-member` generation or retrieval call. Entitlement Service creates the Ping Profile and stores team member details in its own store at invite acceptance, without calling Customer Mgmt Service — there's nothing to establish there yet.

A team member's `analyticalId` is created the first time they log in, via the shared `POST /v1/analytical-id { [JWT] }` endpoint's JWT branch (Decision 17): `pingUsername` isn't found → generate a new row with `status = BOOTSTRAP` in the single `AnalyticalId` table, lazily create the MoEngage customer (`customer_id` only), and write an `EnrichmentWorkItem` row (Decision 33) → `201`. The scheduled enrichment job (§2.7) then sources `firstName`/`lastName`/`email`/`userRole` from Entitlement Service, and the company-level business attributes (`licensingAuthorityName`, `businessActivity`, `subscriptionPlan`, the consent fields) from Middleware/Casa Service/OPCRM by `companyRim` (Decision 22/28/29) — the same calls an owner's row goes through, since none of them are gated by role. Only `preferredLanguage` is skipped, since that one call is keyed by `personalRim`, which a team member never has (Decision 14). The job then flips the row to `status = COMPLETE` and pushes `companyRimEncrypted`/`companyPingIdentifier` plus all of the above, never `companyPersonalIdentifier`/`preferredLanguage` (Decision 14/19/28). A login before that job has run is a hit on a `BOOTSTRAP` row — same normal-trigger handling as an owner's (Decision 27/32) — and every login after enrichment is a plain `COMPLETE` hit → `200`. See Decisions 17/18 for why one generation path covers both roles, and Decision 28 for why only `preferredLanguage`, not the other business-attribute fields, stays owner-only.

## 2.10 Migrating existing customers — approach

A customer who predates this feature already has a MoEngage profile, keyed by whatever identifier Customer Mgmt Service used before `analyticalId` existed — `"company_rim:{companyRim}"` for every such customer confirmed so far (see § 5, item 35). Rather than a dedicated sequence diagram, the approach is a two-step **seed-then-switch** merge, reusing the two identifiers Decision 19 already activates (`companyPingIdentifier`, `companyPersonalIdentifier`):

1. **Seed** (one-time batch job, ahead of cutover — Decision 37): write `companyPingIdentifier`/`companyPersonalIdentifier` onto the customer's *old* MoEngage profile, addressed by its legacy `customer_id`. This resolves to a single existing profile, so MoEngage treats it as a plain attribute update — no merge evaluated yet.
2. **Switch** (no new code needed — reuses the already-designed push from Decision 17/19): the first time that customer's `analyticalId` profile goes through async enrichment (§2.7) — whether triggered directly at JWT-branch generation or later via a `BOOTSTRAP` row's day-to-day JWT, every trigger now converges on the same worker (Decision 33) — it carries the same identifier values. MoEngage's Cross-Profile Identifier Matching then fires automatically, merging the old profile's full history onto the new `analyticalId` profile — no dedicated migration API call on MoEngage's side.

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
- `firstName` — the one profile value in this envelope that is **not** encrypted (Decision 21); it's returned in the same plain form sent to MoEngage's `u_fn`. **Stored eagerly**: written at the moment it's first sourced, which is now only at the async enrichment worker (§2.7) for every origin — owner, team-member, and edge-case-owner rows alike (Decision 17/22/33) — not recomputed per read or per MoEngage push. Responses and MoEngage calls both just read the already-encrypted column. One rule applies everywhere a value crosses *any* service boundary — external vendor or internal caller: the raw value lives only in the Customer Mgmt Service DB, every other party only ever sees the encrypted form. The two composite MoEngage identifiers (`companyPersonalIdentifier`, `companyPingIdentifier`, Decision 19) are **not** part of this envelope — they aren't stored columns at all, only built on demand at MoEngage-push time from the fields above.
- `isNew` / `linked` / `deleted` — the call-specific outcome flag, as shown in each sequence diagram.
- A field not yet linked is `null`, not omitted — so callers can distinguish "not known yet" from a response-shape error.
- `status` in the envelope is **derived**, not the internal column read as-is: the internal `status` column (`BOOTSTRAP` | `COMPLETE` | `ONBOARDING_FAILED`, Decision 3/30) collapses `BOOTSTRAP` and `COMPLETE` into the same external `"ACTIVE"` value — the caller sees the same thing whether enrichment has finished or not, since either way the row is live and not failed. Only `ONBOARDING_FAILED` passes through as its own external value. Whether callers should instead see the `BOOTSTRAP`/`COMPLETE` distinction directly is open — see Decision 32.

**Resolved:** `pingUsernameEncrypted` joins the envelope alongside `leadIdEncrypted`, `companyRimEncrypted`, `personalRimEncrypted`. Decision 6 previously kept `pingUsername` out of every external payload, encrypted or not; Decision 19 now sends `pingUsernameEncrypted` to MoEngage itself (inside `companyPingIdentifier`), so withholding it from internal callers here would be a tighter restriction than the one already relaxed for the external vendor. The raw (unencrypted) `pingUsername` still never leaves Customer Mgmt Service in any form (Decision 6); `leadId`'s encrypted form now does, for BI/analytics correlation (Decision 31) — its raw form still doesn't.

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
- JWT (required; claims used: `pingUsername`, `role`, `companyRim`, `personalRim` — the latter two are absent on an onboarding-role JWT and only present on a day-to-day-role JWT, `personalRim` empty for a team member — see Decision 25)

**Output**
- `200` / `201` — `analyticalId`, `isNew`. For a day-to-day-role JWT whose row has `status = COMPLETE`: the full envelope is populated — `companyRimEncrypted`/`pingUsernameEncrypted`/`personalRimEncrypted` (or `null` for a team member), `firstName`/`emailEncrypted` — no scheduling happens. For a day-to-day-role JWT whose row still has `status = BOOTSTRAP`: this is a normal, expected hit (Decision 27/32, not an anomaly) — those same fields are still `null` (enrichment hasn't run yet), `isNew: false`, and the response additionally writes an `EnrichmentWorkItem` row (§2.7, Decision 33) that fills them in and pushes to MoEngage later. For a `201` (team member first login, or the edge-case owner with no row at all — Decision 17): `companyRimEncrypted` and `pingUsernameEncrypted` are populated immediately (freshly generated); `personalRimEncrypted` likewise, or `null` for a team member — but the row itself starts at `status = BOOTSTRAP`, same as any other new row (Decision 17/33), so `firstName`/`emailEncrypted` are still `null` here too, filled in later by the same async enrichment job (§2.7, sourcing from Entitlement Service's `getTeamMembers` for every origin — Decision 22/29); `leadIdEncrypted` is always `null` on this path — this call never carries a `leadId`. `status` in the envelope is `"ACTIVE"` in every case above.
- error (contract TBD, see Decision 27) — either an onboarding-role JWT with no matching row at all, or a day-to-day-role JWT whose row has `status = ONBOARDING_FAILED` (two systems disagreeing about whether onboarding succeeded). Neither case returns a plain `200`/`201`.

### `POST /v1/analytical-id/owner/link-lead`

**Input**
- `deviceId` (string, required)
- `leadID` (string, required)

**Output**
- `200` — `analyticalId`, `linked: true`, `leadIdEncrypted` (now populated, and pushed to MoEngage as a plain attribute for BI/analytics correlation — see Decision 31). `companyRimEncrypted`/`personalRimEncrypted` still `null` (not yet enriched). `status: "ACTIVE"`.
- `404` — `{ error: "unknown deviceId" }` (no envelope).

### `POST /v1/analytical-id/owner/link-ping-profile`

**Input**
- `deviceId` (string, required)
- `ping-profile-name` (string, required)

**Output**
- `200` — `analyticalId`, `linked: true`. `pingUsernameEncrypted` is now populated (Decision 19); `leadIdEncrypted` carries over if already set by `link-lead`; `companyRimEncrypted`/`personalRimEncrypted` still `null`. `status: "ACTIVE"`. No MoEngage push happens on this call — `pingUsernameEncrypted` is only pushed later, as part of async enrichment (§2.7).
- `404` — `{ error: "unknown deviceId" }` (no envelope).

### `POST /v1/analytical-id/owner/onboarding-failed`

**Input**
- `leadId` (string, required)

**Output**
- `200` — `analyticalId`, `deleted: true`. `status` becomes `"ONBOARDING_FAILED"` on the underlying row (only valid while it was `BOOTSTRAP`, see Decision 3/13). Whether this response should also carry the full envelope, for consistency with the other calls above, is still open — see Decision 24.
- `404` — `{ error: "unknown leadId" }` (no envelope).
- `409` — `{ error: "already completed onboarding — cannot mark as failed" }` (no envelope — the `leadId`'s row already has `status = COMPLETE`).

## API definition

_(link to swagger)_

## Decisions

1. **Resolved: `deviceId` is not reinstall-stable, which only matters pre-login.** Once `pingUsername` exists, retrieval goes through the JWT branch (Decision 9/16) and never looks at `deviceId` again — a reinstall post-login has no effect. The open case: a reinstall **during** anonymous pre-login onboarding (before any `pingUsername` link) presents a new `deviceId`, orphaning the previous anonymous `AnalyticalId` row and minting a second one — losing whatever pre-login MoEngage tracking had accumulated on the first. Pre-login continuity stays best-effort; not resolved further here.
2. **Resolved: a mismatch between `deviceId` and the JWT's `pingUsername` is acceptable — no cross-check, flagging, or logging needed.** `deviceId` is only crucial during the initial, pre-login stages of onboarding (Decision 9's no-JWT branch), where it's the sole identity available before any `pingUsername` link exists. Once a JWT is present, `pingUsername` is authoritative for identity and lookup; `deviceId` is stored only for audit and is correctly ignored for matching purposes (Decision 9). A device already linked to a different `pingUsername` than the one in the JWT (e.g. a shared or re-sold device, or simply a reinstall post-login) is expected and not treated as an anomaly.
3. **Resolved: a single physical table, `AnalyticalId`, with a `status` discriminator — superseding the earlier two-table (`AnalyticalIdStaging`/`AnalyticalIdFinal`) design.** Motivation: a single place to update the MoEngage profile for an owner (the async enrichment worker, §2.7), rather than two separate creation/promotion paths. `analyticalId` (PK); `deviceId`, `leadId`/`leadIdEncrypted`, `pingUsername`/`pingUsernameEncrypted` fill in gradually during onboarding (no-JWT branch → `link-lead` → `link-ping-profile`); `companyRim`/`companyRimEncrypted`, `personalRim`/`personalRimEncrypted`, `firstName`, `lastName`, `email`/`emailEncrypted`, and the Decision 28 business attributes (`userRole`, `preferredLanguage`, `licensingAuthorityName`, `subscriptionPlan`, `businessActivity`, `emailMarketingConsent`/`emailMarketingConsentApprovalTime`, `phoneMarketingConsent`/`phoneMarketingConsentApprovalTime`) are all nullable, populated by async enrichment (§2.7) for every origin alike — owner, team member, and edge-case owner (Decision 17/33) — never written at row-creation time. `status` is `BOOTSTRAP` | `COMPLETE` | `ONBOARDING_FAILED`. A CHECK constraint (Decision 30) restores the completeness guarantee the old `AnalyticalIdFinal` table got for free from its `NOT NULL` columns: `companyRim`/`pingUsername` must be present whenever `status = COMPLETE`. No union view is needed anymore — every lookup in this document targets `AnalyticalId` directly.
4. **Resolved: `MoEngage customer_id = analyticalId`, and every Track User call uses `update_existing_only: false` (the default).** Per MoEngage's docs: "if the `customer_id` does not exist, a new user is created with the attributes or events" (Data API request body) — this holds for *any* Data API call, Track User or Track Event alike. This matters because the mobile app's own MoEngage SDK may fire an `identifyUser`/event call tied to `analyticalId` right after the anonymous `deviceId`-only generation step, asynchronously from this backend's own Track User calls — so there's no reliable way to know, from MoEngage's internal processing order, which call actually arrives first. `update_existing_only: false` is idempotent either way (creates if missing, updates if present), so it applies unconditionally to every Track User call in every diagram — no call in this document should ever pass `update_existing_only: true`.
5. **Resolved: `link-lead` pushes only `leadIdEncrypted` to MoEngage — superseding the earlier open question about consent fields.** Marketing consent is no longer sourced from the request at `link-lead` at all; it's pulled from OPCRM during async enrichment instead (Decision 29/31), since OPCRM is the system of record and already holds it from lead creation. `leadIdEncrypted` is pushed here specifically because it's the only identifier that survives an onboarding abandoned before enrichment ever runs — see Decision 31 for the full rationale.
6. **Resolved: the raw `leadId` never leaves Customer Mgmt Service; `leadIdEncrypted` now does, as the one exception — see Decision 31.** `analyticalId` remains the only identifier sent to MoEngage in the clear. Every other value that crosses to MoEngage (`companyRim`, `personalRim`, `pingUsername`, `email`, and now `leadId`) goes encrypted with reversible, deterministic symmetric encryption, not a one-way hash — same plaintext always → same ciphertext, so each stays joinable/matchable, and an authorized actor can decrypt it back with the same key. `firstName`/`lastName` are the exception in the other direction: Decision 21/28 send them unencrypted, mapped to MoEngage's own standard `u_fn`/`u_ln` attributes. See § 4 (Customer Model) for the complete field-by-field list of what's sent, in what form, and when.
7. **Key management & encryption mode.** Key held in Azure Key Vault. Plain AES-ECB or AES-CBC-with-fixed-IV give determinism but leak patterns; recommend **AES-SIV** (RFC 5297) or similar deterministic-authenticated-encryption mode instead. Also confirm: is the key fetched from Key Vault per call, or cached in-process with rotation handled separately? And which other service/actor is authorized to decrypt `companyRimEncrypted`/`personalRimEncrypted` when reading it back from MoEngage?
8. **Resolved: `ONBOARDING_FAILED` is a terminal marker that can only be set while `status = BOOTSTRAP` — never reachable once `status = COMPLETE`.** A failed onboarding is, by construction, always a `BOOTSTRAP` row — enrichment can't happen without `companyRim`, and `onboarding-failed` is rejected (`409`) if the row has already reached `COMPLETE` (item 13). The row stays for audit, not deleted; only the MoEngage profile is hard-deleted (24h buffer, Delete Users API). Open: if the same `leadId` retries onboarding later, does it reuse this `ONBOARDING_FAILED` row (re-activating it, re-creating the MoEngage profile), or does retry always mint a fresh `analyticalId` row?
9. **Resolved: `POST /v1/analytical-id` always takes `deviceId`; the JWT is the only optional part of the request.** Which of the two paths below runs depends solely on whether a JWT is present — `deviceId` itself is never used to pick the path, and in the JWT path it's stored but not looked up (never a combined check between the two).
   - **JWT provided** → extract `pingUsername` from the claim, look up `analyticalId` **by `pingUsername`**. Full routing/generation mechanics are covered in Decision 17 (generation) and Decision 26 (role-based routing) rather than restated here.
   - **No JWT** → `deviceId` is the only identity available, so it drives the lookup. First check whether this `deviceId` is already linked to *any* `pingUsername`.
     - Already linked → **reject (`401`)**, forcing re-authentication, rather than minting a fresh anonymous `analyticalId` for an already-linked device.
     - Not linked (anonymous/new device) → look up `(deviceId, pingUsername = null)`: found → return it; not found → generate a new `analyticalId` with `pingUsername = null`, `status = BOOTSTRAP`, persist, return it.
   - JWT signature/expiry validation happens upstream at IPIM, before the request reaches Customer Mgmt Service — out of scope here; this service only reads the already-trusted claim.
   - The JWT branch can establish a `pingUsername` linkage on its own (Decision 17); the no-JWT branch can't — it stays device-first, pre-identity, owner-only onboarding, and `link-lead`/`link-ping-profile`/`onboarding-failed` (all under `/owner`) remain the only way a `pingUsername` linkage gets created on that side.
10. **Resolved: the team-member flow has no dedicated Customer Mgmt Service call — see Decision 18.** Entitlement Service (via the mobile app) creates the Ping Profile and owns its own local store — a second system of record for team-member data, separate from the Customer Mgmt Service DB — but never calls Customer Mgmt Service to do so. `analyticalId` creation happens entirely at first login (Decision 17/18).
    - **Resolved: the lookup/create key is `pingUsername` alone**, unique per `pingUsername` — confirmed by the shared endpoint's JWT branch (Decision 9/17), keyed off the JWT's `pingUsername` claim: one row per `pingUsername`, full stop.
    - **Resolved: `companyRim` reaches MoEngage once, at async enrichment (§2.7), not at the `isNew: true` creation call itself.** Same pattern as the owner-edge-case flow (Decision 17/33): the creation call only lazily creates the MoEngage `customer_id`; `companyRimEncrypted` is pushed via Track User once the scheduled worker runs. `pingUsername` itself is never sent to MoEngage — consistent with item 6.
11. **Resolved: encrypted columns are written eagerly, not computed on demand.** `leadIdEncrypted`, `pingUsernameEncrypted`, `companyRimEncrypted`, `personalRimEncrypted` are computed once, at the same time the plain value is first persisted (`link-lead`, `link-ping-profile`, or the shared endpoint's JWT-branch generation — Decision 17); `emailEncrypted` is computed only at the async enrichment worker (Decision 21/22), since `email` is never available before that point for any origin. All are stored alongside the plain column in the Customer Mgmt Service DB. Every later consumer — the Response payload envelope, the MoEngage Track User call — reads the stored ciphertext directly; nothing re-encrypts per read or per send. This still leaves Decision 7's "fetched per call vs. cached" question open, but narrows it specifically to key material used at write time, since read paths don't touch Key Vault at all. The two composite MoEngage identifiers (`companyPersonalIdentifier`, `companyPingIdentifier`, Decision 19) are the one exception: they are *not* stored columns, only built on demand at MoEngage-push time by concatenating already-stored ciphertext.
12. **Proposed: cache the encryption key in-process, answering Decision 7's "per-call vs. cached" question for the write path.** Fetch from Key Vault happens once per Customer Mgmt Service instance (first write after cold start, or after cache expiry/invalidation), not on every `link-lead` / `link-ping-profile` / enrichment-worker / JWT-branch-generation write — all relevant diagrams show a cache-check note before the Key Vault call. Open sub-items, not yet designed:
    - **Refresh policy** — TTL-based background refresh vs. lazy re-fetch on next write after expiry; exact interval not yet chosen.
    - **Rotation safety** — if Key Vault rotates the key, anything encrypted under the old key becomes undecryptable once the cache moves to the new one. Proposal: tag each encrypted column with the Key Vault secret version used to produce it, so decryption fetches/matches that version rather than assuming "whatever's cached now." Not designed further here.
    - **Cache tier** — in-memory per instance is assumed sufficient at expected volume; a shared cache (Redis etc.) would only be needed if cold-start fetch storms against Key Vault become a measured problem.
13. **Resolved: enrichment is a single `UPDATE` on the existing `AnalyticalId` row, triggered by the async worker (§2.7) — superseding the old insert-then-delete promotion between two tables.** The worker's `UPDATE` carries `companyRim`/`companyRimEncrypted`, `personalRim`/`personalRimEncrypted`, `firstName`/`lastName`/`email`/`emailEncrypted`, the Decision 28 business attributes, and flips `status` to `COMPLETE`, all in one statement — the row's `analyticalId`/`deviceId`/`pingUsername`/`leadId` are already there from the `BOOTSTRAP` phase and don't need to be rewritten.
    - **Idempotency, resolved**: the `UPDATE` is naturally idempotent — rerunning it with the same source data is safe. The open risk is the *scheduling* layer running the same work item twice concurrently, not the `UPDATE` itself — see Decision 33.
    - **`onboarding-failed` after enrichment — proposed, flagging for confirmation**: if Open Text calls `onboarding-failed` for a `leadId` whose row is already `COMPLETE` (a race — the enrichment path won concurrently with a stale failure signal), reject with `409` rather than silently no-opping or, worse, hard-deleting a now-real customer's MoEngage profile. Open: should this also raise an alert, since it means two systems disagree about whether onboarding succeeded?
14. **Resolved: a team member never gets a `personalRim`, by construction of the JWT itself.** The JWT's `personalRim` claim is empty/null for a team member (see the "JWT claims" note in the Introduction). `personalRim`/`personalRimEncrypted` stay `NULL` in `AnalyticalId` for that origin because there is structurally nothing to populate them with in the JWT-branch generation (Decision 17).
15. **Open, optional, not blocking: an `origin` (`OWNER` | `TEAM_MEMBER`) discriminator column on `AnalyticalId` would let audits/analytics distinguish the two without inferring it from which nullable columns are populated** — not strictly required, since the CHECK constraint (Decision 30) already guarantees the same shape for every `COMPLETE` row regardless of origin.
16. **Resolved: retrieval for a logged-in user is unified between owner and team member — one endpoint, `POST /v1/analytical-id { deviceId, [JWT] }`.** The JWT branch's logic (extract `pingUsername`, resolve against the single `AnalyticalId` table, return/schedule/generate per Decision 17/27) is identical in shape for both roles, since Decision 3's storage model gives a team member's row and an enriched owner's row (both `status = COMPLETE`) the same shape — indistinguishable to this lookup.
    - The no-JWT branch stays owner/pre-login-onboarding specific; `/v1/analytical-id/owner/link-*` and `/v1/analytical-id/owner/onboarding-failed` remain genuinely owner-only steps — keeping `/owner` in their path usefully contrasts with the shared top-level retrieval call.
    - There is no separate team-member generation or retrieval call — see Decision 18.
17. **Resolved: the shared JWT branch generates a `BOOTSTRAP` row in `AnalyticalId` when `pingUsername` isn't found, then defers completion to async enrichment — no role distinction needed to pick this path.** This is the sole creation path for a team member's `analyticalId`, and also covers any already-authenticated owner with no `analyticalId` yet (an edge case — e.g. a pre-existing customer). Since the JWT carries `pingUsername`, `companyRim`, and `personalRim` as claims (Introduction, "JWT claims"), the generated row persists those immediately using `encrypt()` + the cached Key Vault key (Decision 12), exactly like every other write path — but `firstName`/`email`, and for an owner the Decision 28 business attributes, are still unknown at this point, so the row starts at `status = BOOTSTRAP`, not `COMPLETE`. The call: generates `analyticalId`, persists the `BOOTSTRAP` row, lazily creates the MoEngage customer (`customer_id` only — no attributes yet), and writes an `EnrichmentWorkItem` row (Decision 33) — `201`, `isNew: true`.
    - No role claim is needed to pick this path: a team member's generated row is simply shaped like any team-member row (`personalRim = NULL`, see item 14), so the same logic is correct for both roles without telling them apart. The async enrichment job (§2.7) sources name/email/role from Entitlement Service and company-level attributes from OPCRM/Middleware/Casa Service the same way for every row (Decision 22/29) — the only shape-based branch is whether `personalRim` is present, which gates one Middleware call (`preferredLanguage`, Decision 28) — and flips the row to `COMPLETE`.
    - `deviceId`, if sent alongside the JWT, is stored too (nullable column, already supports this for owner-origin rows) — harmless either way, useful for audit.
18. **Resolved: there is no dedicated `POST /v1/analytical-id/team-member` generation call — team-member creation happens only via Decision 17's JWT-branch generation, at first login.** The JWT branch generates a `BOOTSTRAP` `AnalyticalId` row for any authenticated role (Decision 17), so Entitlement Service has no reason to separately call Customer Mgmt Service at invite-acceptance time — that row would have nothing to be read by until first login anyway. Entitlement Service's own responsibilities (create Ping Profile, persist team member details in its own store) are unchanged.
    - **The timing is fine for team members.** The team member's lazy MoEngage customer appears at first login, with the full `companyRimEncrypted` profile following once async enrichment (§2.7) runs, rather than at invite acceptance — but MoEngage profiles exist to profile *in-app behavior* — a team member has none to track before they ever open the app, so there's nothing lost by waiting for login.
    - **This is exactly why the owner side can't work the same way.** An owner's `analyticalId`/MoEngage profile must exist from the very start of the device-first, pre-login onboarding flow (the Get Analytical ID without JWT diagram) specifically *because* there's in-app behavior worth tracking during onboarding itself, before any JWT exists — matching the Feature description's "stable across the entire lifecycle, pre-login onboarding through authenticated use." Team members have no such pre-login phase at all, which is why their creation can be deferred to first login while an owner's can't.
    - **Per the MoEngage SDK behavior (Decision 4), this is mostly not a gap in practice.** The no-JWT generation step itself pushes nothing via this backend's Track User calls — the first one is `link-lead` — but the mobile app's own MoEngage SDK identifies the user with `analyticalId` as soon as it's returned, and any SDK-side event under that `customer_id` auto-creates the MoEngage profile per the docs cited in Decision 4. So a profile exists from the start in practice, created by the client SDK rather than this backend; the backend's role is only to enrich it with attributes once it has something to add (`link-lead` onward). Worth a one-line confirmation at the forum that this client-side identify-on-generation actually happens as assumed — it's a mobile-app behavior, not something this document specifies or controls.
19. **Resolved: two new MoEngage identifiers — `companyPersonalIdentifier` and `companyPingIdentifier` (names TBD, see item 20) — pair `companyRimEncrypted` with a second encrypted value, so MoEngage's own [Identity Resolution](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) feature can match/merge a profile on more than just `customer_id`.** These are not a separate API concept on MoEngage's side — any key configured as an **active identifier** for the workspace (**Settings > Data > Identity Resolution**, up to five per workspace) is sent exactly like any other key inside a Track User `attributes` object. Per the [Track User API](https://www.moengage.com/docs/api/user/track-user) reference, `customer_id` field description: *"If the User Identity Resolution feature is enabled in your workspace, the attribute parameters in the payload must contain at least one of the identifiers you have activated in your workspace."* Construction:
    - `companyPingIdentifier = companyRimEncrypted + "/" + pingUsernameEncrypted` — sent only at async enrichment (§2.7) now, the single path every trigger (BOOTSTRAP-JWT, team-member generation, owner-edge-case generation — Decision 17/33) converges on; the JWT-branch generation call itself only lazily creates the MoEngage `customer_id`, with no attributes yet.
    - `companyPersonalIdentifier = companyRimEncrypted + "/" + personalRimEncrypted` — sent at the same enrichment step, but **only when `personalRim` is present**: always true for an owner row, by construction — a `COMPLETE` row requires `personalRim` there (including an edge-case owner, Decision 28); never for a team member, since `personalRim` is `NULL` (Decision 14) — in that case `companyPersonalIdentifier` is omitted entirely from the MoEngage call, not sent as `null`.
    - Both identifiers are **computed on demand** at MoEngage-push time from the already-stored `companyRimEncrypted` / `personalRimEncrypted` / `pingUsernameEncrypted` columns (Decision 11); neither composite string is itself persisted anywhere.
    - This requires `pingUsername` to also be encrypted now — `pingUsernameEncrypted` joins the schema (Decision 3), the eager-write list (Decision 11/12), and the Response payload envelope; Decision 6 is updated accordingly (the raw `pingUsername`, still never leaves Customer Mgmt Service — only its encrypted form does, and only inside this composite).
    - **Open, low risk:** the `/` separator inside each composite identifier can itself appear in the ciphertext, depending on the final encryption/encoding chosen (Decision 7, e.g. base64). This doesn't threaten correctness — MoEngage only ever compares these composites for exact-match identity resolution, never splitting them back apart — but worth noting so nobody later assumes either composite value can be reliably parsed back apart.
20. **Partly resolved: activating these two brand-new identifiers is safe; only their final names and the workspace's remaining identifier budget are still open.**
    - **Resolved:** activating a new identifier on a workspace that already has live profiles triggers a one-time background merge of any existing duplicate profiles that already share a value on that identifier at activation time. `companyPingIdentifier`/`companyPersonalIdentifier` are brand-new computed attributes — no profile has ever had a value for either before this feature ships — so that one-time merge finds nothing to do for them; it only matters for an identifier that already has historical data behind it. Activating both ahead of any of this document's other flows is safe.
    - **Open:** `companyPersonalIdentifier` / `companyPingIdentifier` (item 19) are still placeholder names, pending confirmation with whoever owns the MoEngage workspace configuration, and must be registered under **Settings > Data > Identity Resolution** within the workspace's five-identifier limit (confirm how many slots other integrations already use). Merges triggered from that point on are irreversible — review profile retention/merge rules on the same page before activating either identifier in production.
21. **Resolved: two more profile values — `firstName` (plain) and `email` (encrypted, as `emailEncrypted`) — join the MoEngage push at async enrichment (§2.7), the single path every origin now converges on (Decision 17/33).** `firstName` maps to MoEngage's own standard attribute, confirmed against MoEngage's [Standard User Properties](https://www.moengage.com/docs/user-guide/data/imports/overview-imports#standard-user-properties-for-reference) reference: key `u_fn`, "First Name", type String — sent in the clear, not encrypted, since it's a dashboard/personalization-facing standard field, not an internal linkage key like `leadId`/`pingUsername`. `email` is deliberately **not** mapped to MoEngage's standard `u_em` attribute, even though one exists (same reference: key `u_em`, type `string<email>`) — `u_em` expects a real, valid email address and drives MoEngage's own email-channel mechanics (hard-bounce/spam/unsubscribe tracking, per the [Data Export Glossary](https://www.moengage.com/docs/user-guide/data/exports/events/data-export-glossary#tracked-standard-attributes)), so a ciphertext value there would both fail that format expectation and silently corrupt those mechanics. `email` is instead encrypted the same way as `companyRim`/`personalRim`/`pingUsername` (same cached key, Decision 7/12) and sent as a plain custom attribute, `emailEncrypted`, joining the eager-write list of Decision 11.
    - Both are sourced from Entitlement Service's `getTeamMembers` call (Decision 22), uniformly for every row — owner, team member, and edge-case owner alike. The earlier owner/team-member split (OPCRM vs. Entitlement Service) no longer applies.
    - Neither arrives as a request input at creation time (JWT-branch generation) at all, for any origin.
    - `firstName`/`emailEncrypted` also stay in the Response payload envelope, unlike `pingUsername`, which Decision 6 once excluded from every external payload — consistent with the "every later consumer just reads the stored value" rule (Decision 11) already applied to `pingUsernameEncrypted` there too; see Response payload for the full envelope.
22. **Resolved: the enrichment job sources `firstName`/`lastName`/`email`/`userRole` from Entitlement Service, for every row regardless of origin — not from any request, and not from OPCRM.** This happens inside the async enrichment job (§2.7), not synchronously on the generation call. Customer Mgmt Service calls Entitlement Service's team-members endpoint — `getTeamMembers({companyRim})` (exact contract TBD, confirm with Entitlement Service) — passing the row's `companyRim`, and filters the returned list down to the entry whose `pingUsername` matches the row's own `pingUsername`; that entry's `FirstName`, `LastName`, `Email`, and `Role` are then carried through the rest of the flow — `email` encrypted into `emailEncrypted`, `firstName`/`lastName`/`userRole` kept plain — persisted via the enrichment `UPDATE` (Decision 13) and pushed to MoEngage (`u_fn`, `u_ln`, `emailEncrypted`, `userRole`). **Resolved: owner coverage.** Entitlement Service's team-members list for a `companyRim` does include the company owner's own entry, not just invited team members — so this single call covers every row's origin without branching by role. Open:
    - **No-match handling.** What happens if no entry in Entitlement Service's response has a matching `pingUsername` (e.g. a race where Entitlement Service's own store hasn't caught up yet)? Not yet decided — options include retrying the work item later or leaving it `PENDING`/flagged rather than completing with `firstName`/`lastName`/`email`/`userRole` left `NULL`. Until resolved, treat those columns on `AnalyticalId` as nullable (Decision 3), despite this item's normal-path assumption that they're always present.
    - **No longer a hot-path concern.** Moving this lookup into the async job removes the latency/availability coupling the old synchronous design had — an Entitlement Service outage now just delays enrichment (retryable), rather than failing the `POST /v1/analytical-id` call itself. This supersedes the old "extra network call on the hot path" concern.
23. **Open — carried over from § 2's "Get Analytical ID without JWT" diagram:** exact error/race handling for the decide-emit-or-return flow (e.g. two concurrent calls for the same new `deviceId`, both finding no existing row and racing to insert) is flagged on that diagram but not yet designed.
24. **Open — carried over from the `onboarding-failed` endpoint:** should its `200` response also carry the full Response payload envelope, for consistency with every other call in § Endpoints, instead of just `{ analyticalId, deleted: true }`? Not yet decided.
25. **Resolved: the JWT has two distinct shapes depending on role — refining Decision 9's "pingUsername, companyRim, personalRim" claim list, which only ever held for one of them.** An **onboarding-role JWT** (issued at Ping profile creation, §2.6, before any company exists) carries `pingUsername` only — no `companyRim`/`personalRim`, since the company doesn't exist yet. A **day-to-day-role JWT** (issued once the BPMN process in §2.7 transforms the role) carries `pingUsername`, `companyRim`, `personalRim` (`personalRim` empty for a team member) — this is the shape the Introduction and Decision 9 originally described. Both shapes also carry a `role` claim, which §2.4's lookup now reads to pick its branch (Decision 26). Open: confirm the exact claim name and its values (`ONBOARDING` / `OWNER` / team-member equivalent) with whoever owns IPIM's token issuance.
26. **Resolved: §2.4's lookup is routed by the JWT's `role` claim against the single `AnalyticalId` table.** `role == ONBOARDING` → the row (if any) will always have `status = BOOTSTRAP` — an onboarding-role JWT only exists once `link-ping-profile` has already written it (Decision 3). `role` = day-to-day → the same lookup, branching on `status`: `COMPLETE` is a plain hit, `BOOTSTRAP` schedules enrichment (Decision 27/32), `ONBOARDING_FAILED` is an anomaly, not found at all is Decision 17's legitimate generate-path (itself now also a `BOOTSTRAP` row deferred to the same enrichment worker, Decision 33).
27. **Open — one anomaly condition remains from the single-table redesign, and its error contract.** It indicates a disagreement between IPIM's view of the user's role and Customer Mgmt Service's own data, rather than a normal lookup/generate/enrich outcome, and shouldn't be handled silently (returned as a plain `200`/`201` as if nothing were wrong):
    - **Onboarding-role JWT, no row found at all.** `link-ping-profile` is a structural prerequisite for this JWT to exist, so a missing row means the record was lost, never written, or the claim/lookup is wrong.
    - **Day-to-day-role JWT, row found with `status = ONBOARDING_FAILED`.** Role already transformed to day-to-day, but Customer Mgmt Service's own record says onboarding failed — the two systems disagree about whether onboarding actually succeeded.

    (The day-to-day-role-JWT-on-a-`BOOTSTRAP`-row condition that used to be grouped with these is now the normal enrichment trigger — see Decision 32, which supersedes that part of this item.)

    Not yet decided: the exact HTTP status/error body returned to the caller for either remaining condition, and whether either should also trigger an alert/log beyond the API response — both systems disagreeing about onboarding state seems alert-worthy, in the same spirit as the `onboarding-failed`-after-enrichment race already flagged as Open in Decision 13.
28. **Resolved: ten new profile attributes join the MoEngage push at async enrichment (§2.7), used for segmentation/personalization rather than identity linkage — sent plain, matching the `firstName`/Decision 21 pattern, not encrypted like `companyRim`/`personalRim`/`pingUsername`/`email`.** Each is sourced from a specific external call, resolved in Decision 29:
    - `lastName` → MoEngage standard attribute `u_ln` (Last Name), same treatment as `firstName`/`u_fn`; sourced from Entitlement Service's `getTeamMembers` (Decision 22), the same call as `firstName`/`email`.
    - `userRole` (Business Owner / Team Member, plus a more specific application role where applicable) → custom attribute, enables role-based segmentation; sourced from the same Entitlement Service `getTeamMembers` entry, as its `Role` field.
    - `preferredLanguage` (English/Arabic) → custom attribute, drives campaign/push-notification language targeting; sourced from Middleware's `/PartyInq`, called with `personalRim` — **owner-only**, since a team member has no `personalRim` to call it with (Decision 14).
    - `licensingAuthorityName` (e.g. Dubai Economy and Tourism, DMCC, IFZA) → custom attribute; sourced from Middleware's `/PartyInq`, called with `companyRim`.
    - `subscriptionPlan` (Basic/Plus/Premium, per UP by CBD's configured plans) → custom attribute; sourced from Casa Service's `getCurrentSubscriptionPlan`, called with `companyRim`.
    - `businessActivity` (as available in the bank's records) → custom attribute; kept nullable, since the source phrasing ("as available") suggests it isn't always known; sourced from the same Middleware `/PartyInq` call as `licensingAuthorityName`.
    - `emailMarketingConsent`/`emailMarketingConsentApprovalTime` and `phoneMarketingConsent`/`phoneMarketingConsentApprovalTime` (two consent flags, each with its own approval timestamp) → custom attributes, replacing the earlier single aggregate `marketingConsent` field and the earlier per-request consent fields at `link-lead`; sourced from OPCRM, called with `companyRim` (Decision 5/29).

    All ten are persisted as nullable columns on `AnalyticalId` (Decision 3), written eagerly at the same `UPDATE` that performs enrichment (Decision 11/13's pattern) — there's no longer an endpoint carrying them as parameters.

    **Deliberately excluded — deferred to a future lazy-creation path:** `Latest App Version` and `Latest SDK Version` are not added here. Both are mobile-app-session-derived values with no natural source in OPCRM, Middleware, Casa Service, Entitlement Service, or Open Text's company-creation BPMN; sourcing them is deferred to whichever mechanism ends up lazily creating/enriching a MoEngage profile for an already-onboarded, pre-existing customer (see §2.10's seed-then-switch migration, or a similar future lazy-enrichment path) — not yet designed.

    **Resolved: every one of these attributes except `preferredLanguage` now extends to a team-member row too — only `preferredLanguage` stays owner-only.** The earlier assumption that company-level attributes (`licensingAuthorityName`, `subscriptionPlan`, `businessActivity`, the consent fields) don't apply to a team member doesn't hold once they're sourced by `companyRim` rather than gated by role — a team member belongs to the same company, so the same company-level facts apply to them too (§2.9 updated accordingly). `preferredLanguage` alone stays owner-only, since it's the one call keyed by `personalRim`, which a team member never has (Decision 14). An edge-case owner (a day-to-day JWT with no row at all, Decision 17) is treated exactly like any other owner's row — all ten attributes included. Open: whether these ten attributes should also join the Response payload envelope (§3) for consistency with `firstName`/`emailEncrypted` already being there — not addressed here.
29. **Resolved: company/business data now reaches Customer Mgmt Service via four async calls out of the enrichment job (OPCRM, Middleware, Casa Service, Entitlement Service), not a synchronous push from Open Text — superseding the `link-company-details` endpoint entirely.** Open Text's BPMN (§2.7) still creates the company and transforms the Ping role, but no longer calls Customer Mgmt Service to do so. Instead, at async enrichment (§2.7), Customer Mgmt Service calls out to each of these four systems in turn, every one keyed by a value already on the row — `companyRim` (available from the JWT since the row's creation, Decision 17) or `personalRim` where noted — never by `leadId`:
    - **OPCRM** — consent lookup by `companyRim`: `EmailMarketingConsent`/`EmailMarketingConsentApprovalTime`, `PhoneMarketingConsent`/`PhoneMarketingConsentApprovalTime` (Decision 28).
    - **Middleware** — `GET /PartyInq {companyRim}`: `LicensingAuthority`, `BusinessActivity`; and, only when `personalRim` is present (an owner), a second call `GET /PartyInq {personalRim}`: `PreferredLanguage`.
    - **Casa Service** — `getCurrentSubscriptionPlan({companyRim})`: `subscriptionPlan`.
    - **Entitlement Service** — `getTeamMembers({companyRim})`, filtered to the entry matching the row's `pingUsername`: `FirstName`, `LastName`, `Email`, `Role` (Decision 22).

    Because every call is keyed by `companyRim`/`personalRim` rather than `leadId`, the earlier concern about an edge-case owner's row having no `leadId` to look OPCRM up by (it never went through `link-lead`) no longer applies — `companyRim` is already on the row from the moment it's created, for every origin. **Ordering is safe by construction**: Open Text's own step order (Create Customer in Phoenix → Upload EDMS → Update OPCRM → Update Ping role → Update Intuition) guarantees OPCRM — and, as part of the same company-creation process, Middleware/Casa/Entitlement Service — is already updated *before* the role transform, so by the time any day-to-day-role JWT can exist (normal-funnel or edge-case alike), every one of these systems already has what the enrichment call needs. There's no "pull before ready" race to design around; ordinary transient-failure retry on each call is standard integration hygiene, not a special design concern here. Exact request/response contracts for all four calls are still TBD — these are existing external systems' own APIs, not something this document defines.
30. **Resolved: the single-table completeness guarantee is restored via a CHECK constraint, not a second physical table.** `AnalyticalId.status` is `BOOTSTRAP` | `COMPLETE` | `ONBOARDING_FAILED` (Decision 3). On SQL Server / Azure SQL:
    ```sql
    ALTER TABLE AnalyticalId
    ADD CONSTRAINT CK_AnalyticalId_CompleteRequiresCore
    CHECK (status <> 'COMPLETE' OR (companyRim IS NOT NULL AND pingUsername IS NOT NULL));
    ```
    This puts back, at the database level, what `AnalyticalIdFinal`'s `NOT NULL` columns used to guarantee for free: no code path can ever flip a row to `COMPLETE` while `companyRim`/`pingUsername` are still null, whether by a missed status check, a bug in the enrichment worker, or a race. Without this constraint, that invariant would rest entirely on application code remembering to check `status` before trusting `companyRim` — a real, if bounded, regression from the two-table design (see the discussion that led here). The constraint also implicitly blocks `ONBOARDING_FAILED` → `COMPLETE` transitions that skip the core fields, since any transition *to* `COMPLETE` is checked the same way regardless of the row's prior state.
31. **Resolved: `leadId`'s encrypted form now leaves Customer Mgmt Service, superseding Decision 6 for this one identifier — needed for BI/analytics correlation of abandoned onboarding.** An onboarding that stalls anywhere between `link-lead` and enrichment never produces a day-to-day-role JWT at all (the role transform only happens as part of Open Text's company creation, §2.7, which never runs if onboarding is abandoned) — so the async enrichment job (§2.7) is never triggered for that record, and `leadIdEncrypted` can only ever reach MoEngage by being pushed at `link-lead` itself, not later. `leadId` is the one internal identifier OPCRM also knows about, so it's the one that gives analytics a join key back to the CRM lead record for a customer who never completes onboarding. Sent as a **plain custom attribute**, not registered as a MoEngage Identity Resolution identifier (confirmed: purely for BI/analytics correlation, not profile matching/merging) — no identifier-slot budget consumed, no merge-rule design needed. `deviceId` and the raw `pingUsername` are unaffected and still never leave Customer Mgmt Service (Decision 6) — OPCRM has no record to correlate either of them against even earlier in the funnel, so the same justification doesn't extend to them.
32. **Resolved: the day-to-day-role-JWT-on-a-`BOOTSTRAP`-row condition is the normal enrichment trigger, not an anomaly — superseding Decision 27's second bullet (in its pre-redesign form) and the tolerance-window discussion entirely.** Every owner's first post-company-creation request now takes this path: find the row, return the (still-incomplete) `analyticalId`, and schedule enrichment. This is a deliberate trade-off, not an oversight — accepted explicitly in exchange for a single MoEngage write point for owners (Decision 3/13). Consequence worth keeping in view: since enrichment is async and triggered by this request rather than by Open Text's own completion signal, there's now an **unbounded** window (bounded only by "whenever the owner next makes this call, and however long the worker then takes") during which the customer is fully onboarded but their MoEngage profile is still missing company/business attributes — wider than the narrow, BPMN-step-bounded window the old design tolerated. If campaigns ever segment on those attributes, freshly-onboarded customers could be missed for that entire window. Accepted as a product trade-off for this design, not treated as a defect.
33. **Resolved: work items are persisted rows in a dedicated `EnrichmentWorkItem` table (`analyticalId`, `status`: `PENDING`/`IN_PROGRESS`/`DONE`, timestamps), not a message pushed directly to a worker.** Every trigger writes a row here rather than calling a worker directly: §2.4 finding a day-to-day-role JWT on an existing `BOOTSTRAP` row, and §2.4 generating a brand-new row for either a team member's first login or an owner edge case (Decision 17). A scheduled process polls for `PENDING` items and processes them (§2.7).
    - **Resolved: scheduling dedup is a check-then-insert at the caller, not left to the DB alone.** Before inserting, the caller (§2.4's BOOTSTRAP-row branch — the only trigger where a work item could already exist, since the other two triggers always insert against a row just created) runs `SELECT 1 FROM EnrichmentWorkItem WHERE analyticalId AND status IN ('PENDING', 'IN_PROGRESS')`; it only inserts a new `PENDING` row if that returns nothing, and no-ops otherwise. A unique filtered index on `analyticalId` `WHERE status IN ('PENDING', 'IN_PROGRESS')` remains in place as a DB-level safety net for the narrow race between the `SELECT` and the `INSERT` itself (two concurrent requests both passing the check) — so a true duplicate can't land even then. A duplicate that somehow did slip through would be wasteful, not incorrect, since the enrichment `UPDATE` itself is idempotent (Decision 13) — but the check-first design means that shouldn't normally happen.
    - **Open, not yet designed — claim/lock step.** If more than one scheduler instance polls concurrently, two could claim the same `PENDING` item at once. Needs an atomic claim (e.g. `UPDATE ... SET status = 'IN_PROGRESS' WHERE status = 'PENDING'` with `OUTPUT`, or equivalent row-locking read) — not yet designed.

# 4. Customer Model (MoEngage)

Every field this document ever pushes into a MoEngage customer profile, collected in one place. "Identity" marks the fields configured as MoEngage identifiers — `customer_id` itself, plus the two values activated under **Settings > Data > Identity Resolution** (Decision 19/20) — as opposed to plain `attributes`, which only describe the profile and are never matched/merged on.

| MoEngage field | Local source | Form sent | Identity | Populated at | Decision |
|---|---|---|---|---|---|
| `customer_id` | `analyticalId` (generated) | plain | **Yes** — base identifier, not part of the 5-identifier Identity Resolution budget | every push | 4, 6 |
| `companyPingIdentifier` | `companyRimEncrypted + "/" + pingUsernameEncrypted` (computed on demand) | encrypted composite | **Yes** — Identity Resolution identifier | async enrichment (§2.7) only — the single path every origin (owner, team member, edge-case owner) converges on (Decision 17/33) | 19, 20 |
| `companyPersonalIdentifier` | `companyRimEncrypted + "/" + personalRimEncrypted` (computed on demand) | encrypted composite | **Yes** — Identity Resolution identifier | async enrichment (§2.7) only, only when `personalRim` is present — **owner-only, by construction**: `personalRim` exists only for an owner who has completed onboarding (Decision 14); a team member's `personalRim` is always `NULL`, so this identifier is never set for a team member | 19, 20 |
| `companyRimEncrypted` | `companyRim` | encrypted (custom attribute) | No — only a component of `companyPingIdentifier`/`companyPersonalIdentifier` above, not itself registered as an identifier | written at row creation (Decision 17); pushed to MoEngage only at async enrichment (§2.7) | 6, 7, 17 |
| `personalRimEncrypted` | `personalRim` | encrypted (custom attribute) | No | same as above; `null`/omitted for a team member | 6, 7, 14 |
| `leadIdEncrypted` | `leadId` | encrypted (custom attribute) | No — BI/analytics correlation only, not registered as an identifier | `link-lead` | 31 |
| `emailEncrypted` | `email` (Entitlement Service `getTeamMembers`, `Email` field) | encrypted (custom attribute) | No | async enrichment (§2.7) only | 21, 22 |
| `u_fn` | `firstName` (Entitlement Service `getTeamMembers`, `FirstName` field) | plain (MoEngage standard attribute) | No | async enrichment (§2.7) only | 21, 22 |
| `u_ln` | `lastName` (Entitlement Service `getTeamMembers`, `LastName` field) | plain (MoEngage standard attribute) | No | async enrichment (§2.7) only | 22, 28 |
| `userRole` | `userRole` (Entitlement Service `getTeamMembers`, `Role` field) | plain (custom attribute) | No | async enrichment (§2.7) only | 22, 28 |
| `preferredLanguage` | `preferredLanguage` (Middleware `/PartyInq {personalRim}`) | plain (custom attribute) | No | async enrichment (§2.7) only — owner rows only, skipped for a team member (no `personalRim`) | 28, 29 |
| `licensingAuthorityName` | `licensingAuthorityName` (Middleware `/PartyInq {companyRim}`) | plain (custom attribute) | No | async enrichment (§2.7) only | 28, 29 |
| `subscriptionPlan` | `subscriptionPlan` (Casa Service `getCurrentSubscriptionPlan {companyRim}`) | plain (custom attribute) | No | async enrichment (§2.7) only | 28, 29 |
| `businessActivity` | `businessActivity` (Middleware `/PartyInq {companyRim}`, nullable) | plain (custom attribute) | No | async enrichment (§2.7) only | 28, 29 |
| `emailMarketingConsent` | `emailMarketingConsent` (OPCRM, `EmailMarketingConsent`, by `companyRim`) | plain (custom attribute) | No | async enrichment (§2.7) only | 5, 28, 29 |
| `emailMarketingConsentApprovalTime` | `emailMarketingConsentApprovalTime` (OPCRM, `EmailMarketingConsentApprovalTime`) | plain (custom attribute) | No | async enrichment (§2.7) only | 5, 28, 29 |
| `phoneMarketingConsent` | `phoneMarketingConsent` (OPCRM, `PhoneMarketingConsent`, by `companyRim`) | plain (custom attribute) | No | async enrichment (§2.7) only | 5, 28, 29 |
| `phoneMarketingConsentApprovalTime` | `phoneMarketingConsentApprovalTime` (OPCRM, `PhoneMarketingConsentApprovalTime`) | plain (custom attribute) | No | async enrichment (§2.7) only | 5, 28, 29 |

**Never sent to MoEngage, in any form:** the raw (unencrypted) `leadId`, the raw `pingUsername`, `deviceId`. `pingUsernameEncrypted` is also never sent as its own standalone attribute — only as a component of `companyPingIdentifier` (Decision 6). `leadIdEncrypted` is the one identifier that *does* now leave, as a plain (already-encrypted) custom attribute — see Decision 31.

**Identity budget:** two of the workspace's five available Identity Resolution identifier slots (Decision 20) are spent by this document — `companyPingIdentifier` and `companyPersonalIdentifier` — leaving three free for anything else the workspace may need.

# 5. Migration of Existing Customers

Every customer who predates this feature already has a MoEngage profile under a different identifier — not `analyticalId`, since it didn't exist yet. This section covers connecting that existing profile's history to the new `analyticalId` profile, rather than starting each migrated customer's MoEngage history over. See § 2.10 for a summary of the seed-then-switch approach; this section covers the full rationale, the profile retention rules that decide the merge's outcome, and the Decisions behind it.

### Profile retention rules — which profile survives the merge

The Switch push's merge is not symmetric: MoEngage always designates one of the two merging profiles as the **retained** profile (keeps its `customer_id`, becomes the one everything lands on) and the other as the **merged** profile (its full event history and attributes transfer over, then it is deleted). Which one survives is controlled by the workspace's **Profile Retention Rules** — **Settings > Data > Identity Resolution > Merge settings** — evaluated in order:

1. **Rule 1 (optional, attribute-based, empty by default).** Pick any user property. If only one of the two profiles has a value for it, that profile is retained outright and Rule 2 is never consulted. If both profiles have a value for it — even the same value — Rule 1 ties and Rule 2 decides instead.
2. **Rule 2 (tiebreaker, default *Latest Last Seen*).** Whichever profile has the more recent "last seen" activity is retained.
3. **Attribute rules (up to five, independent of Rule 1/2).** Per-attribute merge behavior for specific custom attributes that should combine rather than have one side simply win or lose — e.g. *Sum of values* (used by LTV out of the box). Not relevant to any attribute this document pushes (§ 4) — none of them are configured to combine, so Rule 1/2 retention alone decides all of them.

The identifier that *triggers* this merge — `companyPingIdentifier`/`companyPersonalIdentifier` (Decision 19) — can never usefully serve as the Rule 1 attribute: both merging profiles share that exact value by definition (that's why they merged), so Rule 1 on it always ties and falls straight through to Rule 2.

**Worked example, using the Seed/Switch calls described in § 2.10:**

| | Old profile (Seed call) | New profile (Switch call) |
|---|---|---|
| `customer_id` | `"company_rim:{companyRim}"` | `analyticalId` |
| `companyPingIdentifier` / `companyPersonalIdentifier` | present (just written by Seed) | present (same value) — this is what triggers the merge |
| Other attributes (`emailEncrypted`, `u_fn`, consent fields, years of event history) | present | present — same values, just re-sent |
| Last seen | older — Seed runs once, ahead of cutover (Decision 37) | newer — Switch's push happens at/after cutover |

With no Rule 1 configured and the default Rule 2 (*Latest Last Seen*), the **Switch request wins**: its `customer_id` (`analyticalId`) becomes the surviving profile's identity, the old profile's full event history transfers onto it, and `"company_rim:{companyRim}"` is retired — exactly what Decision 36 assumes. This is also exactly the assumption Decision 38 flags as unverified: if the workspace's Merge settings were ever customized — a Rule 1 attribute added where the *old* profile happens to hold the only value, or the Rule 2 tiebreaker changed away from *Latest Last Seen* — the surviving profile could end up keyed by the legacy `company_rim:{companyRim}` id instead of `analyticalId`, silently breaking every later lookup/push in this document that assumes `analyticalId` is the live `customer_id`.

34. **Resolved: migration uses MoEngage's Cross-Profile Identifier Matching, not the Merge User API.** MoEngage's Merge User API (`merge_data: [{ merged_user, retained_user }]`) is explicitly documented as non-functional in a workspace with Identity Resolution enabled — and Identity Resolution is already this workspace's mechanism for `companyPingIdentifier`/`companyPersonalIdentifier` (Decision 19). The only merge path available is Identity Resolution's own Cross-Profile Identifier Matching: when two profiles share a value on any active identifier, MoEngage merges them automatically, with no separate API call.
35. **Resolved: the existing (pre-Analytical-ID) profile's `customer_id` is already known today — `"company_rim:{companyRim}"`.** This is already the identifier every other MoEngage-facing feature built on top of this customer uses to address them today — not an opaque or unknown legacy ID. So for every existing customer, Customer Mgmt Service already holds, today, the exact identity components (`companyRim`, and `personalRim`/`pingUsername`) needed to reconstruct that old profile's identity — without that customer needing to do anything new (log in, re-onboard, etc.) first.
36. **Resolved: migration mechanism is "seed, then switch" — two Track User calls, no new identifier slot.** Reuses the two identifiers Decision 19 already activates (`companyPingIdentifier`, `companyPersonalIdentifier`) — see § 2.10 for the approach summary:
    - **Seed** — one Track User call addressed by the customer's *old* `customer_id`, with `attributes` carrying the same `companyPingIdentifier`/`companyPersonalIdentifier` value that will later be computed for their `analyticalId` profile (same `companyRim`/`personalRim`/`pingUsername`, same deterministic encryption key as Decision 6/7/19). Because this call resolves to exactly one existing profile via `customer_id`, MoEngage treats it as a Partial Identifier Payload — a plain attribute update, no merge evaluated yet.
    - **Switch** — the Analytical ID draft's own, already-designed push at async enrichment (Decision 19/33): `customer_id: analyticalId`, same identifier values in `attributes`. This time the value already exists on the seeded old profile, so Cross-Profile Identifier Matching (Decision 34) fires automatically and merges the two profiles — no dedicated migration API call on MoEngage's side at all.
    - With the default profile retention tiebreaker (*Latest Last Seen*), the incoming Switch request — the most recent activity — wins: the old profile's full event history and attributes transfer onto the surviving profile, now keyed by `analyticalId`, and the old `customer_id` is retired.
    - This two-step pattern — create a profile without one of its identifiers, then attach that identifier's value in a later call — is MoEngage's own documented, intended way to build up a profile's identity over time (its SDK/API docs describe exactly this as the supported way to "add new identifiers as they become available"), not an edge case Seed/Switch is working against.
37. **Proposed: seed via a one-time batch job ahead of cutover, not inline per-request.** Backfill every pre-existing customer's old profile with `companyPingIdentifier`/`companyPersonalIdentifier` before any of them ever gets an `analyticalId` pushed — reading the same `companyRim`/`personalRim`/`pingUsername` data the existing legacy mapping already held in Customer Mgmt Service's own DB for pre-existing customers. Once seeded, async enrichment (§2.7) — the single path every trigger now converges on, including Decision 17's JWT-branch generation — needs **zero extra code** — the merge happens automatically whenever that customer's `analyticalId` profile is first pushed, whenever that occurs. Rejected alternative: seeding inline on the customer's first post-migration request instead — doubles MoEngage calls on that hot path and adds a confirmed-`200` dependency between them, for no benefit over a one-time batch.
38. **Open — needs MoEngage/UAT validation before this is relied on in production:**
    - **Irreversibility.** Profile merges cannot be undone — test the full seed-then-switch sequence against a staging workspace with real seeded profiles before running it against production.
    - **Old `customer_id` format must hold for every migrating cohort**, not just the `first_funding` nudge feature confirmed in item 35 — needs confirming no older, pre-nudges integration ever used a different scheme for any existing customer.
    - **Timing between Seed and Switch — mostly settled.** Adding an identifier in one call and matching on it in a later call is MoEngage's own documented, intended usage pattern (Decision 36), not an edge case — so this isn't a question of *whether* it works. The one residual gap: no documented minimum propagation delay or synchronicity guarantee specifically for a Track User-triggered cross-profile merge (unlike the documented 48-hour window for a one-time *identifier-activation* merge) — treat Seed's `200` as a precondition for Switch, not fire-and-forget, until MoEngage confirms the exact timing.
    - **Workspace's actual profile retention tiebreaker.** Item 36 assumes the default (*Latest Last Seen*) is still in effect; if **Settings > Data > Identity Resolution > Merge settings** was customized, the surviving profile might not end up keyed by `analyticalId`.
    - **Team-member cohort has only one usable identifier.** `companyPersonalIdentifier` never exists for a team member (`personalRim` is always `NULL`, Decision 14), so their Seed call must use `companyPingIdentifier` alone — depending on their `pingUsername` already being known pre-migration (true for anyone who has already logged in at least once, Decision 10).
    - **Merge audit trail.** Confirm whether an equivalent to the identifier-activation merge report is available for merges triggered by Cross-Profile Identifier Matching, to verify every migrated customer actually merged before declaring migration complete.
    - **Rate limits specific to merge-triggering requests.** Confirm whether a request expected to trigger a profile merge has different rate/batching guidance than the standard Bulk Import/Track User limits in § 6 References.

# 6. References

Official MoEngage documentation for every MoEngage-specific feature this document relies on:

- [Track User API](https://www.moengage.com/docs/api/user/track-user) — `POST /customer/{app_id}`, used for every profile create/update push in this document (Decisions 4, 11, 19, 20). Confirms `attributes` is also where Identity Resolution identifiers are passed, and that `customer_id` is optional once Identity Resolution is enabled.
- [Track Event API](https://www.moengage.com/docs/api/event/track-event) — `POST /event/{Workspace_ID}`, referenced alongside Track User in Decision 4 as the other Data API call sharing the same create-if-missing behavior.
- [Delete Users API](https://www.moengage.com/docs/api/user/delete-users) — `POST /customer/delete`, used in the Failed onboarding cleanup diagram and Decision 8 to hard-delete a MoEngage profile (24-hour buffer, confirmed in this doc).
- [Data Overview](https://www.moengage.com/docs/api/data/data-overview) — reserved keywords and general Data API ingestion behavior, backing the "if `customer_id` does not exist, a new user is created" rule cited in Decision 4.
- [Unified Identity (Identity Resolution)](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution) — the feature behind `companyPersonalIdentifier`/`companyPingIdentifier` (Decision 19/20): up to five workspace-level identifiers, configured under **Settings > Data > Identity Resolution**, matched/merged on across every ingestion path; merges are irreversible.
- [Standard User Properties for Reference](https://www.moengage.com/docs/user-guide/data/imports/overview-imports#standard-user-properties-for-reference) — confirms the standard `u_fn` (First Name), `u_ln` (Last Name) and `u_em` (Email) attribute keys discussed in Decision 21/28.
- [Data Export Glossary — Tracked Standard Attributes](https://www.moengage.com/docs/user-guide/data/exports/events/data-export-glossary#tracked-standard-attributes) — documents `u_em`'s tie to hard-bounce/spam/unsubscribe tracking, the basis for Decision 21's choice to keep `emailEncrypted` off that standard field.
- [Cross-Profile Identifier Matching](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#cross-profile-identifier-matching) — the exact mechanism § 5 (Decision 34/36) relies on: a payload whose identifier values already belong to a different existing profile triggers an automatic, unrejected merge, with no priority order between identifiers.
- [Partial Identifier Payloads](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#partial-identifier-payloads) — confirms § 5's Seed call (Decision 36), addressed by the old `customer_id` alone, resolves to a single profile and is a plain attribute update — no merge is evaluated on that call by itself.
- [Step 2: Review Merge Rules](https://www.moengage.com/docs/user-guide/data/user-data/unified-identity-identity-resolution#step-2-review-merge-rules) — profile retention rules and the default *Latest Last Seen* tiebreaker that Decision 36 relies on to make the Switch request's `analyticalId` the surviving `customer_id`.
- [Types of user merging in MoEngage](https://www.moengage.com/docs/api/user/merge-users#types-of-user-merging-in-moengage) — confirms the Merge User API "is not functional in workspaces where the Identity Resolution feature is enabled," the basis for Decision 34's choice of Cross-Profile Identifier Matching instead.
- [Identity Resolution for Existing Stores](https://www.moengage.com/docs/developer-guide/ecommerce-platforms/shopify/user-profile-management-with-shopify#identity-resolution-for-existing-stores) — documents the separate, one-time merge that fires on *activating* a new identifier ("existing users merge over 48 hours, while new users merge immediately"), distinct from the per-request Cross-Profile Identifier Matching § 5 relies on — the basis for Decision 38's open question on timing.
