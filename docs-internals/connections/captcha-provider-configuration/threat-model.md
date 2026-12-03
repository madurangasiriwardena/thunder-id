# Captcha Provider Configuration Threat Model

This model covers captcha providers as connections in ThunderID: creating, reading, updating, deleting, sharing, declaring, and exporting a `recaptcha` provider, and resolving a provider with its secret key for one verification.

## Overview

A captcha provider holds the keys of a captcha service. The site key is public and is sent to every client that renders the check. The secret key is private: anyone who holds it can verify tokens as ThunderID does, and anyone who can replace it can make every token pass. The score threshold decides how much traffic is blocked, so lowering it turns bot detection off without removing it. The verify URL receives the secret key on every verification, and the script URL names the script clients load on the sign-in page.

Entry points are the `/connections/recaptcha` routes of the connections API, the Console screens built on them, the MCP connection tools, declarative connection documents, and export. The verifier reads providers through one internal call.

Cross-cutting concerns covered elsewhere: encryption of connection secrets and key management at the system crypto layer; organization unit ownership and connection sharing; the permission model behind the connections API; the use of a provider in a flow, which the [bot detection threat model](../../bot-detection/threat-model.md) covers. These are trust inputs here, not re-analysed.

## Scope

This model covers:

- Creating and updating a `recaptcha` provider through the API, the Console, and the MCP tools, including validation and secret key carry-over.
- Reading and listing providers, including masking.
- Resolving a provider with its decrypted secret key for one verification.
- Loading providers from declarative files and exporting them.
- Reporting usages and refusing deletion of a provider in use.

Out of scope (see the referenced companion models):

- Verifying tokens and enforcing the check in flows: [bot detection threat model](../../bot-detection/threat-model.md).
- Sharing policies and organization unit ownership of connections: the connection sharing design.
- Encryption at rest of connection properties: the system crypto layer.

## Architecture

```mermaid
flowchart LR
  subgraph Untrusted
    OP[Operator or API client]
    FILE[Declarative files]
  end
  subgraph Trusted [ThunderID trust boundary]
    API[Connections API<br/>/connections/recaptcha]
    SVC[Captcha connection service]
    FLOW[Flow management<br/>usages]
    VER[Captcha verifier]
    ST[(CAPTCHA_CONNECTION<br/>secret encrypted)]
  end
  OP -->|HTTPS, authenticated| API
  FILE -->|read at startup| SVC
  API --> SVC
  API --> FLOW
  SVC --> ST
  VER -->|resolve by id| SVC
```

### Components

| Component | Task |
| --- | --- |
| Connections API | Authenticates and authorizes the caller, maps payloads, masks the secret key on every response, and reports usages and sharing. |
| Captcha connection service | Validates providers, encrypts the secret key, enforces secret carry-over rules, loads declarative providers as read-only, and resolves a provider for one verification. |
| Flow management | Lists the active flows whose `CaptchaInterceptor` declarations name a provider. |
| Captcha verifier | The only caller of the resolve operation. |
| `CAPTCHA_CONNECTION` table | Stores providers with the secret key encrypted. |

### Actors

#### Actors

| Actor | Description | Roles or permissions |
| --- | --- | --- |
| Connection administrator | Creates, updates, and deletes providers. | `ConnectionCreate`, `ConnectionUpdate`, `ConnectionDelete` |
| Connection viewer | Reads and lists providers and their usages. | `ConnectionView` |
| Flow author | Names a provider in a flow. | Flow management permissions, plus the provider being owned by or shared with the flow's organization unit |
| Operator with file access | Places declarative connection documents. | Access to the deployment's files |
| Captcha verifier | Resolves a provider for one verification. | Internal, no external caller |

#### Entitlement matrix

| Actor | Create or update | Read (secret masked) | Delete | Read secret in plain text | Resolve for verification |
| --- | --- | --- | --- | --- | --- |
| Connection administrator | [Yes] | [Yes] | [Yes] | [No] | [No] |
| Connection viewer | [No] | [Yes] | [No] | [No] | [No] |
| Flow author | [No] | [No] | [No] | [No] | [No] |
| Operator with file access | [Yes] through files | [No] | [No] through the API | [Yes] in files they write | [No] |
| Captcha verifier | [No] | [No] | [No] | [Yes] for one call | [Yes] |

### External Dependencies (not owned)

| Dependency | Description (usage, purpose, authentication, authorization, security) |
| --- | --- |
| Google reCAPTCHA admin console | Where the operator creates the keys and sets the key's domain list. ThunderID does not call it. The domain list is the first defense against a site key used on another site. |
| System crypto layer | Encrypts and decrypts the secret key. Owned by the system crypto design. |

## Threats and mitigations

### Out-of-scope interactions and risks

- Token verification, fail-closed behavior, and the secret key in transit to Google: [bot detection threat model](../../bot-detection/threat-model.md).
- Unauthorized sharing of a provider to another organization unit: the connection sharing design.
- Compromise of the encryption key that protects connection secrets: the system crypto layer.

### Interactions

#### 01: Creating and updating a provider

**Description**

An administrator creates or replaces a provider through the API, the Console, or the MCP tools. The service checks the required fields, `keyType` (only `score`), `scoreThreshold` (0.0 to 1.0), `allowedHostnames` (valid, unique hostnames), and `scriptUrl` and `verifyUrl` (absolute URLs with no user information, query, or fragment; `https`, or for `verifyUrl` also `http` on a loopback host). On update, an omitted or masked `secretKey` keeps the stored secret only while `siteKey` and `verifyUrl` are unchanged. A changed `siteKey` or `verifyUrl` without a new `secretKey` is refused with `CON-1051`. The secret key is encrypted before it is stored. Each attempt publishes a connection audit event.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Connection administrator | Connections API, captcha connection service | `CAPTCHA_CONNECTION` |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant A as Administrator
  participant API as Connections API
  participant S as Captcha connection service
  participant D as CAPTCHA_CONNECTION
  A->>API: POST or PUT /connections/recaptcha
  API->>S: validated payload
  S->>S: check fields and secret carry-over, encrypt secret
  S->>D: store
  API->>A: provider with secretKey masked, or a CON-10xx client error
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-High] | The request carries the secret key |
| Communication medium | [M-NT], [M-DB] | |
| Transport security | [TLS] | On the management API and Console listener |
| Authentication | Management API authentication | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | `ConnectionCreate` or `ConnectionUpdate`, scoped to organization units the caller manages | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Tampering] | An actor who can update connections lowers `scoreThreshold` to `0.0`, or replaces both keys with keys from a Google project they control, so every token passes and bot detection is off while every flow still shows it as on | [No] | Requires `ConnectionUpdate` on the provider's organization unit, which already allows deleting or repointing any connection. Detection depends on the change being audited with its content; see threat 3 |
| 2 | [Operational Risk] | The site key changes and the old secret key is carried over, so every verification fails and every protected sign-in, sign-up, and recovery step fails closed | [No] | A changed `siteKey` requires `secretKey` again, refused with `CON-1051` otherwise. The Console clears the secret field when the site key changes |
| 3 | [Repudiation] | A threshold or key change is made and reverted, and the audit trail records that the connection was updated without what changed, so the interval cannot be reconstructed | [Yes] | Connection changes publish audit events but do not record an old-to-new difference. This is a gap shared by all connection vendors, not introduced here. Recorded as a residual, see checklist item 14 |
| 4 | [Security Risk] | A malformed `allowedHostnames` entry, such as one with a scheme or a wildcard, never matches, or matches more than intended | [No] | Entries must be bare hostnames, matched exactly and case-insensitively. Wildcards, schemes, ports, paths, and duplicates are refused with `CON-1050` |
| 5 | [Information Disclosure] | The secret key appears in a log line, an error message, or a validation response | [No] | Validation errors name the failed rule, never the value. The secret key is not logged on any path |
| 6 | [Information Disclosure] | An actor who can update the provider but cannot read the secret key points `verifyUrl` at a server they control, and receives the secret key on the next verification | [No] | A changed `verifyUrl`, including setting or clearing it, requires `secretKey` again, refused with `CON-1051` otherwise. The Console clears the secret field when the verify URL changes. Covered by AC3.6 |
| 7 | [Elevation of Privilege] | An actor who can update the provider sets `scriptUrl` to a script they control, to read what users type on the sign-in page | [No] | The server never adds a provider's script URL to the Gate Content Security Policy, so the browser blocks a source the operator has not allowed. See the bot detection threat model, interaction 06 |
| 8 | [Security Risk] | `verifyUrl` is pointed at an internal address, making the server call an internal service | [No] by default | The URL must be `https`, or `http` on a loopback host, and the outbound client refuses private and loopback addresses unless the operator turns on `server.allow_private_addresses`. See the bot detection threat model, interaction 03 |

#### 02: Reading and listing providers

**Description**

A viewer reads one provider, lists providers by vendor, or lists them in the flat connection list with `category=captcha-provider`. Every response masks `secretKey`. The site key is returned in full, because it is public.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Connection viewer | Connections API, captcha connection service | `CAPTCHA_CONNECTION` |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant A as Viewer
  participant API as Connections API
  participant S as Captcha connection service
  A->>API: GET /connections/recaptcha/{id}
  API->>S: read
  S->>API: provider, secret still encrypted
  API->>A: provider with secretKey masked
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Medium] | The response holds configuration and a masked secret |
| Communication medium | [M-NT], [M-DB] | |
| Transport security | [TLS] | |
| Authentication | Management API authentication | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | `ConnectionView`, scoped to organization units the caller can see, including providers shared to them | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Information Disclosure] | A viewer reads the secret key in plain text and verifies tokens, or impersonates ThunderID to Google, outside the deployment | [No] | The read path builds the response from the masked value and never decrypts. A viewer cannot read the secret through any API |
| 2 | [Information Disclosure] | A viewer in a unit the provider is shared with learns its settings | [No] | Expected: sharing grants use and view. The secret stays masked. Sharing itself is governed by the connection sharing design |

#### 03: Resolving a provider for verification

**Description**

The verifier calls `ResolveCaptchaConnection(ctx, id)` for each verification. The service returns the provider with its secret key decrypted. The resolved value is used for one call to Google and is never stored, cached, or logged.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Captcha verifier | Captcha connection service | `CAPTCHA_CONNECTION`, system crypto layer |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant V as Captcha verifier
  participant S as Captcha connection service
  participant D as CAPTCHA_CONNECTION
  V->>S: ResolveCaptchaConnection(id)
  S->>D: read
  S->>S: decrypt secret
  S->>V: resolved provider for one call
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-High] | The resolved value holds the secret in plain text |
| Communication medium | [M-IN], [M-DB] | |
| Transport security | [Not Encrypted] | In process |
| Authentication | N/A | Internal call |
| Accessibility | [Internal] | |
| Authorization and Access Control | Only the verifier calls it. The flow's right to use the provider is checked when the flow is saved, see the bot detection model | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Information Disclosure] | The decrypted secret is kept in a cache or a log and outlives the call | [No] | The resolved value is a local value of one verification. It is not cached and has no logging path |
| 2 | [Operational Risk] | A provider changed or deleted after a flow was saved is still used from a stale copy | [No] | The provider is resolved on every verification. A deleted provider makes the check fail closed, which deletion rules prevent while a flow uses it, see interaction 05 |

#### 04: Declarative load, export, and import

**Description**

At startup the service loads connection documents of type `recaptcha` as read-only providers, resolving `ouHandle` to an id. An identifier or name that exists both in a file and at runtime fails loading. Export writes a provider as a document with `secretKey` replaced by a template variable. Import, including a control plane deploying configuration to a gateway, creates or updates a provider from such a document, with the template variable filled from the target's own value store. On a control plane, each write of a provider sends its secret key to the default gateway's value store.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Operator with file access, or an exporting administrator | Declarative loader, exporter | File-based store, export file |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant O as Operator
  participant L as Declarative loader
  participant S as Captcha connection service
  participant E as Exporter
  O->>L: document with secretKey from a variable
  L->>S: load as read-only
  E->>S: read provider
  E->>O: document with secretKey as a template variable
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-High] | A document can carry the secret key |
| Communication medium | [M-FS] | |
| Transport security | N/A | Local files |
| Authentication | File system access | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | File system permissions for loading; export permissions for export | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Information Disclosure] | An export is committed to a repository and leaks the secret key | [No] | Export writes a template variable, never the value. An empty secret is left out |
| 2 | [Operational Risk] | An operator writes the secret key in plain text into a declarative document that is committed to version control | [Yes] | Outside ThunderID's control. The documentation tells operators to supply the secret through a template variable bound to a secret store. Residual below |
| 3 | [Tampering] | A runtime administrator overwrites or deletes a provider defined in a file | [No] | Declarative providers are read-only through the API |
| 4 | [Tampering] | An import replaces a provider's secret key or lowers its threshold | [No] | Import goes through the same validation, owner, and authorization checks as the API. An omitted secret key keeps the stored one only while the site key and verify URL are unchanged |
| 5 | [Information Disclosure] | The captured secret key is readable from the gateway's value store | [No] | It is held as a secret in the gateway's store, with the same protection as the other connection secrets |

#### 05: Usages and deletion

**Description**

A viewer lists the flows that use a provider. Flow management reads the `interceptors` of every active flow and reports each flow whose `CaptchaInterceptor` declaration names the provider in `properties.connectionId`, with behavior `restrict`. Deletion is refused while usages exist, or when usages cannot be determined.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Connection administrator or viewer | Connections API, dependency registry, flow management | `CAPTCHA_CONNECTION`, flow store |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant A as Administrator
  participant API as Connections API
  participant R as Dependency registry
  participant F as Flow management
  A->>API: DELETE /connections/recaptcha/{id}
  API->>R: GetDependencies(captchaConnection, id)
  R->>F: flows naming the provider
  F->>R: usages
  API->>A: refused with usages, or deleted
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Low] | Flow names and identifiers |
| Communication medium | [M-NT], [M-DB] | |
| Transport security | [TLS] | |
| Authentication | Management API authentication | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | `ConnectionView` for usages, `ConnectionDelete` for deletion | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Denial of Service] | A provider in use is deleted, and every protected step fails closed, so no one can sign in, sign up, or recover in the flows that use it | [No] | Deletion is refused while an active flow names the provider, and refused when the registry cannot determine usages |
| 2 | [Operational Risk] | A flow names the provider in a place the usage scan does not read, so the provider is deleted while in use | [No] | The bot detection design allows a provider reference only in `CaptchaInterceptor` properties, which the scan reads. Flow validation refuses an unknown provider, so a flow cannot be saved with a dangling reference |

## Security Review Checklist

### Security considerations

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Are all inputs and outputs validated (syntactic and semantic)? | [Yes] | Field rules and error codes in the specification |
| 2 | Are rate limits in place where necessary? | [N/A] | Management API only |
| 3 | Are permissions, roles, and entitlements defined on the principle of least privilege and business need? | [Yes] | Existing connection permissions, scoped by organization unit |
| 4 | Are authentication and authorization validated at both the UI and API layers, front end and back end, before granting access to resources? | [Yes] | The API enforces them. The Console only hides actions |
| 5 | Are proper isolations in place between components to ensure least-privilege access and reduce the blast radius against lateral movement? | [Yes] | Only the verifier can resolve a secret |
| 6 | Have any default credentials been changed, and are default superuser or root accounts not in use (when using third-party components)? | [N/A] | No provider ships by default |
| 7 | Has the implementation followed best-practice guidelines (OWASP, Kubernetes, vendor, or technology provider)? | [Yes] | Google's guidance to keep the secret key on the server |
| 8 | Are secrets, credentials, and internal-only material kept out of the public source tree and its git history? | [Yes] | Tests use placeholder keys |
| 9 | Was a security-focused code review conducted for this change, and have the findings been addressed? | [No] | To be done on the implementation pull requests |
| 10 | Is Static Analysis (SAST) or IaC scanning conducted, and are findings addressed? | [Yes] | Repository CI |
| 11 | Is Software Composition Analysis (SCA) conducted or integrated into the repository, and are findings addressed (for example FOSSA, Trivy)? | [Yes] | No new dependencies are planned |
| 12 | Is Dynamic (DAST) or API scanning conducted on a non-production setup, and are findings addressed? | [No] | |
| 13 | Are audit logs generated in a standardized format for critical functionality, and available to authorized users to trace critical events and aid incident response? Note the retention period in Comments. | [Yes] | Connection create, update, and delete audit events. Retention is the deployer's choice |
| 14 | Do audit logs for critical configuration changes record the difference between the old and new versions? | [No] | Shared gap across connection vendors. Residual below |
| 15 | Are data in transit and at rest encrypted? | [Yes] | TLS on the API. The secret key is encrypted at rest |
| 16 | Are sensitive values such as credentials and keys stored in a secret store or vault? | [Partial] | Encrypted in the database. Declarative documents should bind the secret to a template variable |
| 17 | Is personal, sensitive, or confidential data kept out of logs? | [Yes] | The secret key is never logged |
| 18 | Have users been given clear instructions for secure usage? | [Yes] | Documentation covers key creation, the domain list, and threshold choice |

### Business impact and resilience

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Has a business impact analysis been done to identify resilience requirements (maximum tolerable downtime, uptime, RPO, RTO)? | [N/A] | Providers are configuration in the existing configuration database and follow its backup and recovery |

Resilience details: providers are backed up with the configuration database. Losing a provider makes every flow that uses it fail closed until it is restored, so operators should keep the keys recoverable from the Google admin console.

### Dependency and component health

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Are dependencies, base images, and runtimes monitored for known vulnerabilities and kept current (for example automated dependency scanning), and are findings addressed? | [Yes] | Repository dependency scanning |
| 2 | Are any End-of-Life or End-of-Service components in use? | [No] | |
| 3 | Is hardening guidance published for operators who deploy the project (optional)? | [Yes] | Key handling guidance in the documentation |

### Privacy considerations

This change stores no personal data. A provider holds service keys and settings only.

## Residual risks (open items)

| Risk | Description | Current Status | Recommendation |
| --- | --- | --- | --- |
| No configuration difference in audit events | A threshold lowered or keys replaced and later reverted cannot be reconstructed from the audit trail. | Shared gap across connection vendors | Record old and new values, with secrets masked, in connection update audit events (tracking: to be filed) |
| Secret key in declarative files | An operator can write the secret key in plain text in a document that ends up in version control. | Documented | Supply the secret through a template variable bound to a secret store |

## Appendix

- References: [Captcha provider configuration specification](spec.md), [Bot detection threat model](../../bot-detection/threat-model.md), Google reCAPTCHA documentation on key settings and server-side verification.

## Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-28 | Initial threat model for captcha providers as connections. |
| 0.2 | 2026-11-28 | Error codes follow the specification's own captcha codes. |
| 0.3 | 2026-12-01 | Interaction 04 covers import and gateway deployment. |
| 0.4 | 2026-12-03 | Following design discussion #7180, a provider has `scriptUrl` and `verifyUrl` fields. Interaction 01 covers their validation, the secret key rule for a changed verify URL, and threats 6 to 8. |
