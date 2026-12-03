# Bot Detection Threat Model

This model covers bot detection in ThunderID flows: declaring the `CaptchaInterceptor` on a flow, telling the client a captcha token is needed, verifying the token with Google reCAPTCHA score-based keys, counting failed attempts, and rendering the check in Gate and the JavaScript SDKs.

## Overview

Bot detection puts a check in front of the flow steps that bots abuse: checking a password, sending a one-time code, creating a user, and starting recovery. A client gets a token from Google and sends it with the step. The server verifies it with Google before the step runs. The check is only as strong as its weakest point: a step it does not cover, a token it accepts that it should not, or a failure it treats as a pass.

Entry points are `POST /flow/execute`, which is public, the flow management API and the Console, where the check is configured, and the outbound call to the provider's verify URL. The check also loads a third-party script into the Gate sign-in page, and the server widens the Gate Content Security Policy for it.

Cross-cutting concerns covered elsewhere: captcha provider storage and the secret key at rest, in the [captcha provider configuration threat model](../connections/captcha-provider-configuration/threat-model.md); the flow engine's execution model, challenge token, and input handling; account lock after failed attempts (#5073); the outbound HTTP client that refuses private addresses; the server's Content Security Policy. These are trust inputs here, not re-analysed.

## Scope

This model covers:

- Validating `CaptchaInterceptor` declarations when a flow is saved.
- Returning the captcha challenge in `additionalData.captcha` with a prompt step.
- Consuming and verifying a token, and the fail-closed behavior.
- Counting failed attempts per identifier and per flow execution, and requesting a token at run time.
- Turning the check on from the create application wizard and the flow builder.
- Loading the reCAPTCHA script and getting a token in Gate and the JavaScript SDKs.
- Adding the provider's sources to the Gate Content Security Policy while a flow uses the provider.

Out of scope (see the referenced companion models):

- Creating, reading, and protecting captcha providers: [captcha provider configuration threat model](../connections/captcha-provider-configuration/threat-model.md).
- Rate limiting by IP address or device, which #2037 excludes.
- Locking accounts after failed attempts: the account lock design (#5073).
- Native iOS, Android, and Flutter SDKs, which this release does not cover.

## Architecture

```mermaid
flowchart LR
  subgraph Untrusted
    U[End user or bot]
    C[Gate or SDK client]
  end
  subgraph Google [Third party]
    GS[reCAPTCHA script]
    GV[siteverify endpoint]
  end
  subgraph Trusted [ThunderID trust boundary]
    FE[Flow execution<br/>/flow/execute]
    IC[CaptchaInterceptor]
    VR[Captcha verifier]
    CS[Captcha connection service]
    RS[(Runtime store<br/>failure counters)]
    FM[Flow management]
  end
  ADM[Flow author or administrator] -->|HTTPS, authenticated| FM
  U --> C
  C -->|load script, get token| GS
  C -->|HTTPS, public| FE
  FE --> IC
  IC --> RS
  IC --> VR
  VR --> CS
  VR -->|HTTPS, secret key| GV
```

### Components

| Component | Task |
| --- | --- |
| Flow management | Refuses invalid `CaptchaInterceptor` declarations: wrong mode or scope, prompt node targets, unknown or unusable providers, invalid properties. |
| Flow engine | Passes interceptor properties, adds the descriptor and the token input to a step, re-shows a prompt when a token is requested, and reports node outcomes to observers. |
| `CaptchaInterceptor` | Decides whether a token is needed, consumes it once, calls the verifier, and keeps failure counts. |
| Captcha verifier | Resolves the provider, calls Google through the outbound client that refuses private addresses, and applies the success, action, hostname, and score checks. Fails closed. |
| Runtime store | Holds failure counters under keyed hashes with a time to live. |
| Gate and JavaScript SDKs | Load the script URL the challenge names, get a token per submit, and send it as `captcha_token`. |
| Security headers middleware | Adds each captcha provider type's fixed sources to the Gate policy while an active flow uses that type. |

### Actors

#### Actors

| Actor | Description | Roles or permissions |
| --- | --- | --- |
| End user | Signs in, signs up, or recovers an account through a protected flow. | None. `/flow/execute` is public |
| Bot | Automates the same requests, with or without a browser. | None |
| Token farm | A human or automated service that solves captchas and sells tokens. | None |
| Flow author | Adds, changes, or removes the check on a flow. | Flow management permissions |
| Application administrator | Turns the check on in the create application wizard. | Application create permission, plus flow create through the wizard |
| Connection administrator | Sets a provider's script URL and verify URL, with the other provider settings. | `ConnectionUpdate` on the provider's organization unit |
| Operator | Sets the Content Security Policy and `server.allow_private_addresses`. | Deployment configuration access |

#### Entitlement matrix

| Actor | Run a protected step | Change the check on a flow | Change the verify or script URL | Change the CSP | Read failure counters |
| --- | --- | --- | --- | --- | --- |
| End user | [Yes] with a passing token | [No] | [No] | [No] | [No] |
| Bot | [No] without a passing token | [No] | [No] | [No] | [No] |
| Flow author | [Yes] with a passing token | [Yes] | [No] | [No], but using a provider type adds its fixed sources | [No] |
| Application administrator | [Yes] with a passing token | [Yes] for the generated sign-in flow | [No] | [No], as for a flow author | [No] |
| Connection administrator | [Yes] with a passing token | [No] | [Yes], a changed verify URL needs the secret key again | [No] | [No] |
| Operator | [Yes] with a passing token | [No] | [No] | [Yes] | [Yes] with runtime store access, as keyed hashes only |

### External Dependencies (not owned)

| Dependency | Description (usage, purpose, authentication, authorization, security) |
| --- | --- |
| Google reCAPTCHA script | Loaded by the client from the provider's script URL, by default on `www.google.com`, and from `www.gstatic.com`, or from `www.recaptcha.net` when the provider uses it. Runs in the sign-in page. Collects browser signals and returns a token. |
| Google `siteverify` endpoint | Called by the server at the provider's verify URL over HTTPS with the secret key, the token, and the client IP. Returns success, score, action, hostname, and error codes. Its availability decides whether protected steps can run. |
| Outbound HTTP client | Refuses private and internal addresses unless `server.allow_private_addresses` is on. Owned by the outbound call design. |
| Account lock (#5073) | Locks an account after failed attempts. Complements the check, does not replace it. |

## Threats and mitigations

### Out-of-scope interactions and risks

- Theft or replacement of the provider's secret key, and a lowered score threshold: [captcha provider configuration threat model](../connections/captcha-provider-configuration/threat-model.md).
- High request volume from one IP address or device: rate limiting, excluded by #2037.
- Password guessing against one account: account lock (#5073).

### Interactions

#### 01: Declaring the check on a flow

**Description**

A flow author saves a flow with a `CaptchaInterceptor` declaration, through the flow management API, the flow builder, or the create application wizard. Flow management refuses a declaration that uses a mode other than `PRE_NODE` or a scope other than `SELECTED`, targets a prompt node or a node missing from the graph, names a provider that does not exist or that the flow's organization unit cannot use, or has invalid properties. The flow builder keeps every interceptor declaration on save.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Flow author or administrator | Flow management, captcha connection service | Flow store |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant A as Flow author
  participant F as Flow management
  participant S as Captcha connection service
  A->>F: create or update flow with interceptors
  F->>F: check mode, scope, targets, properties
  F->>S: provider exists and is usable by the flow's unit
  F->>A: saved, or FLM-1051 to FLM-1053
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Low] | Flow configuration. The provider is named by ID only |
| Communication medium | [M-NT], [M-DB] | |
| Transport security | [TLS] | |
| Authentication | Management API authentication | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | Flow management permissions. Provider use follows connection ownership and sharing | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Security Risk] | The check is declared on the prompt node instead of the executor node, so it fails before the user sees the form, or a flow author works around that by removing the check | [No] | Prompt node targets are refused with `FLM-1051`, and the builder only offers executor nodes |
| 2 | [Security Risk] | A sensitive executor node is left out of `applyTo`, or opts out through `skipInterceptors`, so bots reach it without a token | [Yes] | Coverage is the flow author's choice. The wizard covers every generated node that checks a credential or sends a one-time code. The builder lists protected steps so gaps are visible. Residual below |
| 3 | [Elevation of Privilege] | A flow author in one organization unit names a provider from another unit that was not shared with them | [No] | The provider must be owned by or shared with the flow's organization unit, refused with `FLM-1052` otherwise |
| 4 | [Tampering] | Saving a flow in the builder silently drops its interceptor declarations, turning bot detection off | [No] | The builder sends `interceptors` on save and keeps declarations it does not edit. Covered by AC6.1 |
| 5 | [Elevation of Privilege] | A flow author removes the check to let traffic through | [No] | Requires flow management permissions, which already allow any change to the flow. Flow changes are audited |

#### 02: Presenting a protected step

**Description**

When a prompt step's submit can reach a node with an active check, the engine adds the challenge, with the provider, key type, site key, and action, to the step's `additionalData.captcha` as JSON. With `trigger: after_failures`, it adds it only after the interceptor requests a token.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| End user or bot | Flow execution | Client |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant E as Flow engine
  C->>E: POST /flow/execute
  E->>C: prompt step with additionalData.captcha
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Low] | The site key is public |
| Communication medium | [M-NT] | |
| Transport security | [TLS] | |
| Authentication | None. Flow execution is public, bound by the execution ID and challenge token | |
| Accessibility | [Public] | |
| Authorization and Access Control | N/A | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Information Disclosure] | The response leaks the secret key or provider settings beyond what the client needs | [No] | The descriptor holds only provider, key type, site key, action, and script URL. Covered by AC2.3 |
| 2 | [Spoofing] | An attacker uses the public site key on their own site to collect tokens and replays them against ThunderID | [No] | Google's domain list on the key, and `allowedHostnames` when that list is off, refuse tokens solved on other sites. See interaction 03 threat 3 |
| 3 | [Information Disclosure] | With `trigger: after_failures`, a token request on one identifier but not another reveals which accounts exist | [No] | Counts are kept the same way for identifiers that match no account. See interaction 04 threat 1 |

#### 03: Submitting and verifying a token

**Description**

The client submits the step with `captcha_token`. On `PRE_NODE` of the protected executor node, the interceptor consumes the token once and calls the verifier with the provider ID, the token, and the expected action, which comes from the flow type. A passing token is recorded for the rest of the request, with its connection and action, so the other nodes the same submit runs that check the same connection and action pass without one. The record is not saved with the flow context, so the next submit needs a new token. The verifier resolves the provider and sends the secret key, the token, and the client IP to the provider's verify URL over HTTPS, with a 5 second timeout, through the outbound client that refuses private addresses. The token passes only when Google reports success, the action matches, the hostname is allowed (when the list is not empty), and the score reaches the threshold. Any failure to get a verdict fails the step closed. A failed check returns `ICS-1003` without saying which check failed, and publishes an observability event with a reason code.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| End user or bot | Flow engine, `CaptchaInterceptor`, captcha verifier | Google `siteverify`, protected executor node |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant I as CaptchaInterceptor
  participant V as Captcha verifier
  participant G as Google siteverify
  C->>I: inputs with captcha_token
  I->>V: Verify(connectionId, token, expectedAction)
  V->>G: secret, response, remoteip
  G->>V: success, score, action, hostname
  V->>I: pass or fail, or execution error
  I->>C: node runs, ICS-1003, or server error
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-High] | The outbound request carries the secret key. The inbound request carries the token |
| Communication medium | [M-NT] | |
| Transport security | [TLS] | The verify URL must be `https`, or `http` on a loopback host, whose traffic never leaves the machine |
| Authentication | The secret key authenticates ThunderID to Google | |
| Accessibility | [Public] for `/flow/execute`, [Internal] for the outbound call | |
| Authorization and Access Control | N/A | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Security Risk] | A bot omits `captcha_token`, hoping the check treats a missing token as nothing to check | [No] | With `trigger: always`, a missing token fails with `ICS-1003`. With `after_failures`, a missing token when one is needed returns the prompt with the token requested, and the node does not run. Covered by AC3.3 and AC4.2 |
| 2 | [Spoofing] | A bot replays one passing token across many attempts | [No] | The input is one-time use and is cleared after the attempt. Google refuses a token verified before. Covered by AC3.5 |
| 3 | [Spoofing] | A token solved on another site with the same public site key is accepted | [No] | Google's domain list refuses it by default. When the operator turns the list off, `allowedHostnames` refuses it. With both off, the residual is recorded below |
| 4 | [Spoofing] | A token issued for a low-risk action, such as `signup`, is used on `login` | [No] | The reported action must equal the expected action. Covered by AC3.2 |
| 5 | [Spoofing] | A token farm or a browser bot that imitates human behavior gets tokens with passing scores | [Yes] | Inherent to score-based checks. The threshold trades blocked bots against blocked users. Account lock and the failure counter still apply. Residual below |
| 6 | [Denial of Service] | Google is unreachable, slow, or returns errors, and every protected step fails | [Yes] | Fail closed by design: a pass on failure would let bots through during any outage they can cause or wait for. Bounded by the 5 second timeout. Observability events with reason `unavailable` let operators alert on it. Residual below |
| 7 | [Denial of Service] | Bots send many requests with junk tokens, so ThunderID makes many calls to Google, using up the Google project's quota or raising its bill | [Yes] | One call per submit to a protected node, with the 5 second timeout bounding open connections. Requests are not limited per IP, which #2037 excludes. Residual below |
| 8 | [Information Disclosure] | The error tells a bot which check failed, so it can tune its tokens | [No] | Every failed check returns the same `ICS-1003`. Reason codes go only to debug logs and observability events. Covered by AC3.6 |
| 9 | [Security Risk] | A provider's verify URL is pointed at an internal address, making ThunderID call an internal service with the secret key | [No] by default, [Yes] when `server.allow_private_addresses` is `true` | Only a connection administrator can set the URL. It must be `https`, or `http` on a loopback host. The outbound client refuses private and loopback addresses unless the server-wide `server.allow_private_addresses` is on. Residual below |
| 10 | [Information Disclosure] | An actor who can update a provider but cannot read its secret key points the verify URL at a server they control, and receives the secret key on the next verification | [No] | A changed verify URL requires the secret key again, refused with `CON-1051` otherwise, so the actor must already know it. Covered by AC3.6 of the captcha provider configuration specification |
| 11 | [Repudiation] | Attack volume and failed checks are not visible, so an attack goes unnoticed | [No] | Each failed check publishes an observability event with the application, node, and reason code |
| 12 | [Tampering] | A connection administrator points the verify URL at a server that reports every token as passing, turning the check off while flows still show it | [No] | Requires `ConnectionUpdate`, which already allows lowering the threshold to `0.0` or replacing the keys. The change needs the secret key and is audited. See the captcha provider configuration threat model, interaction 01 threat 1 |
| 13 | [Spoofing] | A token that passed once is used to pass other checks: in a later submit, or in the same submit against another connection, which can have a stricter threshold, or another action | [No] | The engine keeps the passed connection and action only for the request that verified the token, and only a check against the same connection and action passes on it. The record is not saved with the flow context, so the next submit needs a new token. Covered by AC3.7 |

#### 04: Counting failed attempts and requesting a token

**Description**

With `trigger: after_failures`, the engine reports each protected node's outcome to the interceptor. A failure the user can retry, such as a wrong password, increments two counts: one in the runtime store keyed by an HMAC-SHA256, with a server key, of the flow ID and the normalized identifier, with a time to live of `failureWindowSeconds`, and one in the flow execution's `SharedData`. A completion clears both. When either count reaches `failureThreshold` and no token is sent, the interceptor returns `INCOMPLETE`. The engine shows the prompt again with the token requested, and discards the inputs submitted in that request.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| End user or bot | Flow engine, `CaptchaInterceptor` | Runtime store, flow execution state |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant C as Client
  participant E as Flow engine
  participant I as CaptchaInterceptor
  participant R as Runtime store
  C->>E: submit without captcha_token
  E->>I: PRE_NODE
  I->>R: read count for HMAC(flow, identifier)
  I->>E: INCOMPLETE, captcha_token requested
  E->>C: prompt again with additionalData.captcha
  Note over E,I: after a node runs
  E->>I: OnNodeOutcome(failed or completed)
  I->>R: Increment or delete
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Medium] | Counter keys are derived from usernames |
| Communication medium | [M-NT], [M-DB] | Runtime store over the network for Redis |
| Transport security | [TLS] to clients. Runtime store transport follows its own configuration | |
| Authentication | None for flow execution | |
| Accessibility | [Public] | |
| Authorization and Access Control | N/A | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Information Disclosure] | A bot learns which usernames exist, because only real accounts reach the threshold and get a captcha | [No] | Identifiers that match no account are counted the same way. Covered by AC4.3 |
| 2 | [Security Risk] | A bot spreads attempts across many accounts and new flow executions, staying under the threshold everywhere, so the check never turns on | [Yes] | Inherent to a failure-based trigger. `trigger: always` is the default and the wizard's choice, and the documentation recommends it for public applications. Residual below |
| 3 | [Security Risk] | A bot uses variants of one username, such as different case or spacing, to split the count | [No] | Identifiers are trimmed and lower-cased before hashing. Variants that the account lookup treats as the same account but normalization does not are recorded as a residual |
| 4 | [Security Risk] | Parallel failed attempts each read the same count and write it back, so most failures are lost | [No] | The runtime store gains an atomic `Increment`. Covered by AC4.5 |
| 5 | [Denial of Service] | An attacker fails attempts on a victim's username so the victim must pass the check | [No] | The victim gets an invisible score check, not a lock. The count clears on the victim's next success and expires after the window |
| 6 | [Privacy Risk] | Anyone who reads the runtime store recovers usernames from counter keys by hashing likely values | [No] | Keys are HMAC-SHA256 with a key held by the server, not plain hashes, and expire after the window |
| 7 | [Information Disclosure] | A password submitted with a request that needed a token is kept in flow state until the user returns with a token | [No] | The engine discards the inputs of that request. The user enters them again |

#### 05: Turning the check on in the Console

**Description**

An administrator turns on "Bot detection" in the create application wizard and picks a provider. The generated sign-in flow declares the check with `trigger: always` on every generated node that checks a credential or sends a one-time code. A flow author can also configure the check in the flow builder.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| Application administrator or flow author | Console, application and flow management APIs | Flow store |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant A as Administrator
  participant W as Console wizard
  participant F as Flow management
  A->>W: toggle on, choose provider
  W->>W: generateFlowGraph with hasCaptcha
  W->>F: create sign-in flow with CaptchaInterceptor
  F->>W: saved, or FLM-105x
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-Low] | |
| Communication medium | [M-NT] | |
| Transport security | [TLS] | |
| Authentication | Console session | |
| Accessibility | [Restricted] | |
| Authorization and Access Control | Application and flow management permissions. The server validates the flow, as in interaction 01 | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Security Risk] | The administrator assumes the toggle protects sign-up and recovery too, and leaves them open | [Yes] | The toggle text says it protects sign-in. The wizard does not change sign-up and recovery, which come from organization unit defaults. Residual below |
| 2 | [Tampering] | A crafted request bypasses the wizard and creates a flow with a weak or broken declaration | [No] | The server validates every declaration, whatever the client. The wizard is not a security control |

#### 06: Rendering the check in the client

**Description**

When a step carries `additionalData.captcha`, Gate or the SDK loads the challenge's `scriptUrl` as given, gets a token with the action on submit, and sends it as `captcha_token`. If the script fails, the client shows an error and does not submit. The shipped Gate Content Security Policy is enforcing. While an active flow uses a captcha provider type, the server adds that type's fixed sources to the Gate policy only. A provider's own `scriptUrl` on another source is not added, so the operator must add that source.

**Assets involved**

| Initiator | Intermediate | Target |
| --- | --- | --- |
| End user | Gate or SDK, Google reCAPTCHA script, security headers middleware | Flow execution |

**Data flow**

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant H as Security headers middleware
  participant G as Google script
  participant E as Flow execution
  B->>H: GET Gate page
  H->>B: page with the Gate policy and the fixed sources of provider types in use
  B->>G: load scriptUrl
  B->>G: execute with action on submit
  G->>B: token
  B->>E: inputs with captcha_token
```

**Security considerations**

| Area | Response | Comments |
| --- | --- | --- |
| Data confidentiality | [C-High] | The script runs in the page where users type passwords |
| Communication medium | [M-NT] | |
| Transport security | [TLS] | The script URL must be `https` |
| Authentication | N/A | |
| Accessibility | [Public] | |
| Authorization and Access Control | N/A | |

**Threat assessment**

| ID | Category | Threat | Materializable | Mitigation / comment |
| --- | --- | --- | --- | --- |
| 1 | [Security Risk] | A compromised or malicious third-party script runs in the sign-in page and reads what users type | [Yes] | The script is loaded only on steps that carry the descriptor. The server adds only the fixed reCAPTCHA paths on Google's hosts, on the Gate path only. Subresource integrity is not possible, because Google changes the script without notice. Residual below |
| 2 | [Operational Risk] | The script is blocked by the CSP, so nobody can submit a protected step | [Yes], only for a script URL outside the fixed sources | The server adds the fixed sources while a flow uses the provider type. A custom script source needs the operator to add it. The client shows an error rather than submitting without a token. Residual below |
| 3 | [Security Risk] | A bot skips the client and calls `/flow/execute` directly | [No] | The server decides and verifies. The client only collects the token |
| 4 | [Privacy Risk] | Loading the script sends the user's IP address, browser signals, and cookies to Google, which needs a legal basis in some regions | [Yes] | Bot detection is off unless an administrator turns it on. The documentation tells deployers to cover reCAPTCHA in their privacy notice and consent setup. Raised on #2037. Residual below |
| 5 | [Elevation of Privilege] | A connection administrator sets a provider's script URL to a script they control, to read what users type on the sign-in page | [No] | The server never adds a provider's script URL to the policy, only the fixed sources of the provider type. The browser blocks any other source unless the operator adds it. Covered by AC7.7 |
| 6 | [Security Risk] | The provider sources are allowed on every Gate page while any flow uses the provider type, including pages of applications that use no captcha | [Yes] | The server cannot tell which application a Gate page is for before it loads. The sources are fixed reCAPTCHA paths on Google's hosts, and a script from them still needs the page to load it. Residual below |
| 7 | [Operational Risk] | A node of a cluster serves a stale set of sources after a flow on another node starts or stops using a provider type | [Yes] | The node that saves the change refreshes at once, and every node refreshes at least every 60 seconds. A stale set either blocks the script for up to that time, and the client shows its error, or keeps the sources for up to that time |

## Security Review Checklist

### Security considerations

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Are all inputs and outputs validated (syntactic and semantic)? | [Yes] | Declarations are validated on save. Tokens are verified on use |
| 2 | Are rate limits in place where necessary? | [No] | Rate limiting by IP or device is excluded by #2037. Residual below |
| 3 | Are permissions, roles, and entitlements defined on the principle of least privilege and business need? | [Yes] | Existing flow and connection permissions |
| 4 | Are authentication and authorization validated at both the UI and API layers, front end and back end, before granting access to resources? | [Yes] | The server validates declarations and verifies tokens. The client is not trusted |
| 5 | Are proper isolations in place between components to ensure least-privilege access and reduce the blast radius against lateral movement? | [Yes] | Only the verifier handles the secret key |
| 6 | Have any default credentials been changed, and are default superuser or root accounts not in use (when using third-party components)? | [N/A] | |
| 7 | Has the implementation followed best-practice guidelines (OWASP, Kubernetes, vendor, or technology provider)? | [Yes] | Google's server-side verification guidance, including the action and hostname checks |
| 8 | Are secrets, credentials, and internal-only material kept out of the public source tree and its git history? | [Yes] | Tests use a fake verify server and placeholder keys |
| 9 | Was a security-focused code review conducted for this change, and have the findings been addressed? | [No] | To be done on the implementation pull requests |
| 10 | Is Static Analysis (SAST) or IaC scanning conducted, and are findings addressed? | [Yes] | Repository CI |
| 11 | Is Software Composition Analysis (SCA) conducted or integrated into the repository, and are findings addressed (for example FOSSA, Trivy)? | [Yes] | The reCAPTCHA script is loaded at run time, not bundled |
| 12 | Is Dynamic (DAST) or API scanning conducted on a non-production setup, and are findings addressed? | [No] | |
| 13 | Are audit logs generated in a standardized format for critical functionality, and available to authorized users to trace critical events and aid incident response? Note the retention period in Comments. | [Yes] | Flow changes are audited. Failed checks publish observability events. Retention is the deployer's choice |
| 14 | Do audit logs for critical configuration changes record the difference between the old and new versions? | [No] | Shared gap in flow and connection audit events |
| 15 | Are data in transit and at rest encrypted? | [Yes] | TLS to clients and to Google. Counters hold only keyed hashes |
| 16 | Are sensitive values such as credentials and keys stored in a secret store or vault? | [Partial] | The secret key is encrypted in the database, see the provider model |
| 17 | Is personal, sensitive, or confidential data kept out of logs? | [Yes] | Tokens, identifiers, and the secret key are not logged |
| 18 | Have users been given clear instructions for secure usage? | [Yes] | Documentation covers trigger choice, protected steps, CSP entries for a custom script source, and privacy notices |

### Business impact and resilience

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Has a business impact analysis been done to identify resilience requirements (maximum tolerable downtime, uptime, RPO, RTO)? | [No] | Protected steps depend on Google's availability. Deployers decide whether that fits their uptime targets |

Resilience details: a Google outage stops every protected step. Operators should alert on observability events with reason `unavailable`, and can remove the check from a flow during a long outage. Failure counters live in the runtime store and are lost on a restart of an in-memory store, which only resets counts.

### Dependency and component health

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Are dependencies, base images, and runtimes monitored for known vulnerabilities and kept current (for example automated dependency scanning), and are findings addressed? | [Yes] | No new server dependencies |
| 2 | Are any End-of-Life or End-of-Service components in use? | [No] | See the Google key migration open question in the specification |
| 3 | Is hardening guidance published for operators who deploy the project (optional)? | [Yes] | CSP entries for a custom script source, the script and verify URLs, and trigger choice |

### Privacy considerations

| # | Consideration | State | Comments |
| --- | --- | --- | --- |
| 1 | Is the purpose and legal basis for processing personal data clearly defined? | [Partial] | The purpose is bot detection. The legal basis is the deployer's to establish, and the documentation says so |
| 2 | Are the collection, storage, processing, sharing, archival, and disposal of personal data aligned with the data minimization principle? | [Yes] | ThunderID sends Google only the token and the client IP. Counters keep a keyed hash for the window only |
| 3 | Is personal data stored securely? | [Yes] | Keyed hashes with a time to live |
| 4 | Are privacy notices updated to reflect any new processing or changes to purpose and legal basis? | [No] | The deployer's notice must cover reCAPTCHA. The documentation tells them |
| 5 | Is access to personal data granted on a need-to-know basis? | [Yes] | |
| 6 | Are data retention requirements considered? | [Yes] | Counters expire after `failureWindowSeconds`. Google's retention is Google's |
| 7 | Is there a process to dispose of personal data on request in a timely manner while meeting retention requirements? | [N/A] | Counters expire on their own within the window |
| 8 | Are records of personal-data processing maintained in the project's data inventory or records of processing? | [No] | The deployer records Google as a processor |

## Residual risks (open items)

| Risk | Description | Current Status | Recommendation |
| --- | --- | --- | --- |
| Uncovered steps | A flow author can leave a sensitive node out of `applyTo` or let it opt out with `skipInterceptors`. | Accepted, shown in the builder | Keep the wizard's coverage complete. Consider a builder warning for unprotected credential and one-time code nodes |
| Passing tokens from token farms and human-like bots | Score-based checks can be beaten at a cost. | Inherent | Combine with account lock. Tune the threshold. Bot management services can be added through the `Assessor` extension point |
| Fail closed on Google outage | Protected steps stop when Google is unreachable. | Accepted by design | Alert on reason `unavailable`. Document how to remove the check during an outage |
| Outbound call volume and Google cost | Junk tokens still cause one call each to Google. | Accepted, rate limiting excluded by #2037 | Track a rate limiting feature by IP or device (tracking: to be filed) |
| Verify URL to a private address | Possible only when the server-wide `server.allow_private_addresses` is on. | Bounded by connection administrator access and the operator's setting | Keep the setting off unless needed. The URL must be `https`, or `http` on a loopback host |
| Domain check turned off | With Google's domain list off and `allowedHostnames` empty, tokens from other sites are accepted. | Documented | Require `allowedHostnames` when the domain list is off |
| Distributed attempts under the threshold | `trigger: after_failures` does not stop attempts spread across accounts and new executions. | Accepted, `always` is the default | Recommend `always` for public applications |
| Identifier variants | Variants that the account lookup treats as one account but trimming and lower-casing do not can split counts. | Open | Normalize the same way the account lookup matches identifiers |
| Wizard covers sign-in only | Administrators may expect sign-up and recovery to be covered. | Stated in the toggle text | Protect sign-up and recovery in the flow builder |
| Third-party script in the sign-in page | The reCAPTCHA script runs where users type passwords and cannot use subresource integrity. | Accepted for reCAPTCHA | The server adds only the fixed reCAPTCHA paths, on the Gate path only |
| Custom script source not in the CSP | A provider's script URL outside the fixed sources is blocked until the operator adds its source. | Documented | Show a clear client error. Document the entry next to the script URL field |
| Provider sources on every Gate page | While any flow uses a provider type, its fixed sources are allowed on Gate pages of applications that use no captcha. | Accepted | Narrow the policy per application if Gate later learns the application before the page loads |
| Personal data sent to Google | IP address and browser signals go to Google. | Raised on #2037 | Deployers cover it in privacy notices. Track an alternative provider (tracking: to be filed) |

## Appendix

- References: [Bot detection specification](spec.md), [Captcha provider configuration threat model](../connections/captcha-provider-configuration/threat-model.md), Google reCAPTCHA documentation on score-based keys and server-side verification, [OWASP Automated Threats to Web Applications](https://owasp.org/www-project-automated-threats-to-web-applications/).

## Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-28 | Initial threat model for bot detection in flows with Google reCAPTCHA score-based keys. |
| 0.2 | 2026-11-29 | The shipped Gate CSP is enforcing, not report-only. |
| 0.3 | 2026-12-03 | Following design discussion #7180: the verify URL and script URL are provider fields that a connection administrator sets, and a changed verify URL needs the secret key again; the server adds each provider type's fixed sources to the Gate CSP, never a provider's own script URL. New threats in interactions 03 and 06. |
| 0.4 | 2026-12-04 | The action comes from the flow type. A passing token covers the other protected nodes of the same request, never a later one. New threat 13 in interaction 03. |
| 0.5 | 2026-12-07 | A token that passed covers only checks against the same connection and action in the same request. Threat 13 covers checks against another connection or action. |
