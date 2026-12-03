# Bot Detection Specification

- **Status:** Draft
- **Version:** 0.7
- **Related documents:** [Feature issue #2037](https://github.com/thunder-id/thunderid/issues/2037), [Feature issue #5748](https://github.com/thunder-id/thunderid/issues/5748), [Captcha provider configuration specification](../connections/captcha-provider-configuration/spec.md), [Design discussion #7180](https://github.com/thunder-id/thunderid/discussions/7180), [Design discussion #3004](https://github.com/thunder-id/thunderid/discussions/3004), [Design discussion #2375](https://github.com/thunder-id/thunderid/discussions/2375), [Design discussion #3667](https://github.com/thunder-id/thunderid/discussions/3667), [Threat model](threat-model.md)

## Summary

Deployments protect sign-in, sign-up, and account recovery from automated traffic with measures in front of the server, such as a web application firewall. Captcha-based bot protection inside flows is not available yet. The engine has a `CaptchaInterceptor`, but the default distribution ships no captcha provider for it.

This specification turns on the existing `CaptchaInterceptor` in the default distribution and makes it usable:

- A flow declares the check on the executor nodes that do sensitive work, such as checking a password, sending a one-time code, creating a user, or starting recovery. The check names a captcha provider. The reCAPTCHA action comes from the flow type.
- The server tells the client, in the `/flow/execute` response, when a step needs a captcha token and how to get one.
- A built-in verifier checks the token with Google reCAPTCHA score-based keys, using the provider from the [captcha provider configuration specification](../connections/captcha-provider-configuration/spec.md).
- The check runs on every attempt, or only after repeated failed attempts for the same identifier.
- The create application wizard can turn the check on for the generated sign-in flow. The flow builder can add it to any flow.
- Gate and the JavaScript SDKs render the check.

Three choices differ from earlier design discussions:

- The check runs as `PRE_NODE` on executor nodes, not as `PRE_REQUEST` ([#3004](https://github.com/thunder-id/thunderid/discussions/3004)). The first request of a flow has no page yet, so it cannot carry a token, and a prompt node runs once before the user has seen it.
- The site key is sent in the step response, not through `/flow/meta`. The step response can carry a decision made at run time, and `/flow/meta` describes a flow before it runs.
- The provider is a connection, not a property of the flow ([#2375](https://github.com/thunder-id/thunderid/discussions/2375)) or a deployment setting. The secret key is managed in one place.

The verifier contract in `pkg/thunderidengine` changes, which is a breaking change for applications that embed the engine and supply their own verifier.

## Architecture

```mermaid
sequenceDiagram
    participant C as Client (Gate or SDK)
    participant G as Google reCAPTCHA
    participant E as Flow Engine
    participant I as CaptchaInterceptor
    participant V as Captcha Verifier
    participant S as Captcha Connection Service

    C->>E: POST /flow/execute
    E-->>C: Prompt step with additionalData.captcha
    C->>G: Load the script from scriptUrl, execute with action
    G-->>C: Token
    C->>E: POST /flow/execute with inputs and captcha_token
    E->>I: PRE_NODE on the protected executor node
    I->>V: Verify(connectionId, token, expectedAction)
    V->>S: ResolveCaptchaConnection(connectionId)
    S-->>V: Keys and settings
    V->>G: POST verifyUrl (secret, token, remoteip)
    G-->>V: success, score, action, hostname
    V-->>I: Result
    I-->>E: Complete or Failure
    E->>E: Run the executor node, or return the failure
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Flow graph builder and flow management | Validate `CaptchaInterceptor` declarations when a flow is created or updated. |
| Flow engine | Pass interceptor properties to interceptors, add the captcha descriptor to a step, re-present a prompt when an interceptor asks for a token, and report node outcomes to interceptors that observe them. |
| `CaptchaInterceptor` | Decide whether a token is needed, consume it, call the verifier, and count failed attempts. |
| Captcha verifier | Resolve the provider, call Google, and apply the provider's checks. |
| Runtime store | Hold failed attempt counters with a time window. |
| Console | Turn the check on in the create application wizard and configure it in the flow builder. |
| Gate and JavaScript SDKs | Load the provider script, get a token for each submit, and send it as `captcha_token`. |

## Detailed design

### Declaring the check on a flow

A flow declares the check in its `interceptors` array:

```json
{
  "name": "CaptchaInterceptor",
  "mode": "PRE_NODE",
  "scope": "SELECTED",
  "applyTo": ["basic_auth", "send_sms_otp"],
  "properties": {
    "connectionId": "<captcha provider id>",
    "trigger": "always"
  }
}
```

| Property | Required | Default | Contract |
|---|---|---|---|
| `connectionId` | Yes | | A captcha provider the flow's organization unit can use, under the same rules that apply to HTTP connections referenced by a flow. |
| `trigger` | No | `always` | `always` checks every attempt. `after_failures` checks only after repeated failed attempts. |
| `failureThreshold` | No | `3` | With `after_failures`, the number of failed attempts that turns the check on. From 1 to 20. |
| `failureWindowSeconds` | No | `900` | With `after_failures`, how long a failed attempt counts. From 60 to 86400. |
| `identifierInput` | No | `username` | With `after_failures`, the input whose value identifies the account being tried. |

A flow declares the interceptor at most once, and its `applyTo` lists every node it protects. Every step of the flow then gives the client the same challenge.

The reCAPTCHA action the token must carry comes from the flow type: `login` for `AUTHENTICATION`, `signup` for `REGISTRATION`, `recovery` for `RECOVERY`, and the flow type in lowercase for the others, such as `user_onboarding`. A flow author does not set it, so a flow cannot name an action reCAPTCHA refuses, and renaming a flow does not change it.

#### Validation

A flow create or update is refused when a `CaptchaInterceptor` declaration:

- Is the flow's second `CaptchaInterceptor` declaration.
- Uses a mode other than `PRE_NODE`, or a scope other than `SELECTED`.
- Has an `applyTo` entry that is missing from the graph, is a prompt node, or is a node the flow runs before its first prompt, such as `START`. A client gets a token only from a prompt it was shown, so a check before the first prompt would fail every time.
- Has a `connectionId` that is missing or does not resolve to a captcha provider the flow can use.
- Has a `trigger`, `failureThreshold`, `failureWindowSeconds`, or `identifierInput` that breaks the rules in the table.

`scope: ALL` is refused because it would include prompt nodes. A node can still opt out with `skipInterceptors`.

#### Export and import

A flow's export carries its interceptor declarations with every field, and an import of the document declares them again. A flow deployed to a gateway therefore keeps its check. The import validates the declaration under the rules above, so the provider it names is imported first.

### Interceptor properties at run time

`core.InterceptorContext` gains a `Properties` field. The interceptor runner fills it with a copy of the declaration's properties for each call. Today the properties are stored on the interceptor unit but never reach the interceptor, so the interceptor cannot read `connectionId`.

### Telling the client a token is needed

A prompt step whose submit needs a captcha token carries the challenge in its `additionalData`, under the key `captcha`, as a JSON string:

```json
{
  "data": {
    "additionalData": {
      "captcha": "{\"provider\":\"recaptcha\",\"keyType\":\"score\",\"siteKey\":\"<site key>\",\"action\":\"login\",\"scriptUrl\":\"https://www.google.com/recaptcha/api.js?render=<site key>\"}"
    }
  }
}
```

- The challenge goes in `additionalData` because it is the one part of a step every client passes on: the JavaScript SDKs hand a sign-in renderer `additionalData` and drop other fields. `additionalData` holds strings, so the challenge is JSON, as the consent prompt already is.
- The engine looks at the nodes the next submit of the step can run: the paused node, which runs again, and each action's next node, following every route, up to the next prompt or end. It follows a node that can be skipped, such as a conditional prompt, to its `onSkip` target. At a call node it goes on in the called flow from its start, and when the submit can end a called flow, it goes on in the calling flow from its call node's next node. A called flow that cannot be loaded is logged and left out. When a `PRE_NODE` interceptor that applies to one of them can describe a challenge, the first one found is attached.
- An interceptor that cannot describe its challenge, for example because its provider cannot be read, is logged and left out. The step is still returned, so routes the check does not protect stay usable, and the protected node refuses the submit because no token comes with it.
- The step's `additionalData` is copied before the challenge is added, so the challenge belongs to that step and does not carry over to later ones.
- With `trigger: always`, the challenge appears every time such a step is shown. With `trigger: after_failures`, it appears only after the interceptor asks for a token, as described in the next section.
- `scriptUrl` is the provider's script URL, or the provider type's default, with the client parameters added, such as `render=<siteKey>`. The client loads it as given and does not build it, so a provider on another network, such as `www.recaptcha.net`, needs no client change.
- The site key is public, so sending it to clients is safe. The secret key never leaves the server.
- `captcha_token` is not listed in `data.inputs`. Clients render a step from `data.meta.components`, and an input listed only in `data.inputs` is neither rendered nor checked by them. The engine still accepts `captcha_token` on the submit, because the interceptor declares it as an input of the node it protects.
- A flow's interceptor units carry their interceptor from the moment the flow's graph is built, so the inputs an interceptor declares are known before it first runs. Before this, a fresh flow's first submit dropped the token, since the paused prompt did not yet count it as an input it asks for.
- `captcha_token` is declared one-time use. The client gets a new token for every submit, because a reCAPTCHA token can be verified only once and expires soon after it is issued.

#### Interceptor inputs requested at run time

Today the engine adds the inputs of every interceptor that applies to a node to the inputs it asks for, every time. That works for `trigger: always`, and fails for `trigger: after_failures`, where the token is needed only sometimes.

The interceptor framework gains interceptor-requested inputs, the part [#3667](https://github.com/thunder-id/thunderid/discussions/3667) deferred:

- An interceptor declares each input as static or requested. A static input is added every time, as today. A requested input is added only when the interceptor returns it.
- An interceptor returns status `INCOMPLETE` with the inputs it needs and engine outputs, such as the captcha descriptor.
- When a `PRE_NODE` interceptor on an executor node returns `INCOMPLETE`, the executor node does not run. The engine shows the prompt that led to the node again, with the requested inputs and the descriptor added. The inputs submitted in that request are discarded, so a password is not kept between requests, and the user enters it again.

The captcha interceptor declares `captcha_token` as static with `trigger: always`, and as requested with `trigger: after_failures`.

### Verifying a token

On `PRE_NODE`, the interceptor:

1. Decides whether a token is needed. With `trigger: always`, it is. With `trigger: after_failures`, it is when a failure count has reached the threshold.
2. Returns `COMPLETE` without calling the verifier when no token is needed, or when a token passed earlier in the same request against the same connection and action.
   The engine keeps that result in request data, which ends when the flow pauses. A token therefore covers every protected node one submit runs, such as a password check followed by sending a one-time code, and no later submit. A node protected after a redirect, such as a federated sign-in callback, always fails, because the callback carries no token. Protect the nodes before the redirect instead.
3. Returns `INCOMPLETE` with `captcha_token` requested when a token is needed, the trigger is `after_failures`, and no token was sent.
4. Otherwise consumes `captcha_token` and calls the verifier, with the action of the flow's type as `ExpectedAction`. A passing token is recorded in the request data.

#### Verifier contract

`providers.CaptchaValidationProvider` changes to:

```go
type CaptchaVerificationRequest struct {
    // ConnectionID is the captcha provider to verify against.
    ConnectionID string
    // Token is the token the client sent.
    Token string
    // ExpectedAction is the action the token must have been issued for.
    ExpectedAction string
}

type CaptchaVerificationResult struct {
    // Success reports whether the token passed every check.
    Success bool
    // Score is the score the provider gave, when it gives one.
    Score float64
    // Action is the action the provider reported for the token.
    Action string
    // Hostname is the site the provider reported the token was solved on.
    Hostname string
}

type CaptchaValidationProvider interface {
    Verify(ctx context.Context, req CaptchaVerificationRequest) (*CaptchaVerificationResult, *common.ServiceError)
}
```

New request fields can be added later without breaking implementations. The client IP is not in the request: the built-in verifier reads it from the request metadata in `ctx`.

#### Built-in reCAPTCHA verification

The built-in verifier:

1. Resolves the provider with `ResolveCaptchaConnection`.
2. Sends `secret`, `response`, and `remoteip` to the provider's verify URL, or the provider type's default, using the outbound client that refuses private and internal addresses, with a 5 second timeout.
3. Passes the token only when all of these hold:
   - `success` is `true`.
   - `action` equals `ExpectedAction`.
   - `hostname` is in the provider's `allowedHostnames`, when that list is not empty.
   - `score` is at least the provider's `scoreThreshold`.
4. Treats the error codes `missing-input-secret`, `invalid-input-secret`, and `bad-request` as a server error and logs them, since they mean the provider is configured wrongly rather than that the token is bad.
5. Logs Google's other `error-codes` and the failed check at debug level. It never returns them to the client.
6. Publishes a flow observability event for each failed check, with the application ID, the node ID, and a reason code (`missing`, `rejected`, `action`, `hostname`, `score`, or `unavailable`), so operators can monitor attack volume. The reason code is not returned to the client.

| Outcome | Interceptor result | Client sees |
|---|---|---|
| Token passes | `COMPLETE` | The executor node runs. |
| Token missing when required with `trigger: always` | `FAILURE` | `ICS-1003` "Invalid captcha". |
| Token fails any check | `FAILURE` | `ICS-1003` "Invalid captcha". |
| Provider not found | Execution error | A server error. The cause is logged. |
| Google unreachable, timeout, a non-success HTTP status, or a malformed response | Execution error | A server error. The cause is logged. |

The check fails closed. When the verdict cannot be obtained, the executor node does not run. A failed check does not say which check failed, so a bot cannot tune its tokens against it.

#### Registration

- The server registers the built-in verifier, so the default distribution registers `CaptchaInterceptor`. The control plane registers it as well, so it accepts flows that declare the interceptor; it never verifies tokens itself.
- The verifier lives in the captcha connection package and reads providers through it, so a decrypted secret key never crosses a package boundary.
- The verifier picks the implementation by the provider's type. `recaptcha` is the only type.
- An application that embeds the engine can still supply its own verifier through `thunderidengine.WithCaptchaValidationProvider`. It replaces the built-in one.
- `flow.interceptors` in the deployment configuration can still leave the interceptor out.

### Counting failed attempts

With `trigger: after_failures`, the interceptor keeps two counts. The check turns on when either reaches `failureThreshold`.

- **Per identifier.** The key is an HMAC-SHA256, with a key held by the server, of the flow ID and the normalized value of `identifierInput` (trimmed and lower-cased). A plain hash would let anyone who reads the runtime store recover usernames by hashing likely values. It is kept in the runtime store with a time to live of `failureWindowSeconds`. An identifier that matches no account is counted the same way as one that does, so the check does not reveal which accounts exist.
- **Per flow execution.** The count is kept in the interceptor's `SharedData` for the flow execution.

#### Observing node outcomes

A `POST_NODE` interceptor runs only when a node completes, so it never sees a failed attempt. The engine gains an optional interface that interceptors can implement:

```go
type NodeOutcomeObserver interface {
    // OnNodeOutcome is called after a node the interceptor applies to has run.
    OnNodeOutcome(ctx *InterceptorContext, outcome NodeOutcome)
}
```

`NodeOutcome` tells whether the node completed or returned a failure the user can retry, such as a wrong password. The captcha interceptor increments both counts on a failure and clears them on completion. It does nothing with `trigger: always`.

#### Atomic increment

`providers.RuntimeStoreProvider` has no atomic increment, and a read followed by a write loses counts when a bot sends parallel requests. The interface gains:

```go
// Increment adds one to the integer at key and returns the new value. A missing or expired key
// starts at one with the given time to live. An existing key keeps its time to live.
Increment(ctx context.Context, namespace RuntimeStoreNamespace, key string, ttlSeconds int64) (int64, error)
```

The Redis store uses `INCR` and sets the expiry when the result is 1. The database store uses one upsert statement. The in-memory store uses a mutex. Counters use a new namespace.

### Built-in sign-in protection in the create application wizard

The sign-in options step of the create application wizard gains a "Bot detection" toggle card, next to multi-factor authentication.

- When the toggle is on, the wizard asks for a captcha provider. It selects the only provider when exactly one exists. When none exists, it links to creating one.
- `generateFlowGraph` gains the options `hasCaptcha` and `captchaConnectionId`.
- With `hasCaptcha`, the generated sign-in flow declares one `CaptchaInterceptor` with `trigger: always`, applied to the generated executor nodes that check a credential or send a one-time code.
- The wizard does not change the sign-up and recovery flows. Those come from the organization unit defaults and are protected in the flow builder.

### Flow builder

#### Keeping interceptors on save

The flow builder does not read or write `interceptors` today, so saving a flow removes its interceptor declarations. `CreateFlowRequest` and `UpdateFlowRequest` gain `interceptors`, and the builder keeps declarations it does not edit unchanged.

#### Bot detection settings

The flow settings panel gains a "Bot detection" section with:

- A captcha provider select, which lists the providers the flow can use.
- The protected steps, a multi-select of the flow's executor nodes.
- The trigger, "Every attempt" or "After failed attempts", with the threshold and window shown for the second.
- The identifier input, shown for "After failed attempts".

The panel writes one `CaptchaInterceptor` declaration. A declaration the panel cannot represent, for example one with an unsupported trigger, is shown as read-only with a note.

The hidden `CAPTCHA` element with variant `RECAPTCHA_V2` and its adapter, property factory, and simulation sketch are removed.

### Gate and SDKs

When a step's `additionalData.captcha` names `provider: recaptcha` and `keyType: score`, Gate:

1. Loads the challenge's `scriptUrl` once per URL, as soon as the step is shown, with the page's CSP nonce. A load that takes longer than 10 seconds or fails is given up and tried again on the next submit.
2. On submit, calls `grecaptcha.execute(siteKey, { action })` and waits for the token, showing the step as busy meanwhile.
3. Sends the token as `captcha_token` with the other inputs.
4. Shows the reCAPTCHA badge that the script places on the page.

A step without a challenge is submitted at once, as before. If the script cannot load or the call fails, Gate shows "The security check could not load. Check your connection and try again." and does not submit.

Sign-in and sign-up read the challenge from the `additionalData` their render props carry. The recovery render props carry none, so recovery reads it from each step the SDK reports through `onFlowChange`.

The JavaScript SDKs add the same behavior to their flow components under the SDK development specification, and a custom renderer can replace it through `extensions`.

#### Content Security Policy

The shipped server configuration enforces a Content Security Policy on the Gate path (`config/resources/server_configs/csp.yaml`). Its scripts are limited to the server and the page nonce, and it allows no frames. The reCAPTCHA script itself loads with the page nonce, but the scripts it loads and the frame it opens would be blocked.

The server adds the sources a provider needs to the Gate policy while a flow uses that provider:

- The security headers middleware already builds the policy for each Gate and Console response. For a Gate response, it adds the sources of every captcha provider type that an active flow's `CaptchaInterceptor` declaration uses.
- Each provider type has a fixed list of sources in code. A provider's script loads more files and opens frames from hosts its script URL does not show, so the list is not derived from the URL. For `recaptcha`:

  | Directive | Sources |
  |---|---|
  | `script-src` | `https://www.google.com/recaptcha/`, `https://www.gstatic.com/recaptcha/`, `https://www.recaptcha.net/recaptcha/` |
  | `frame-src` | `https://www.google.com/recaptcha/`, `https://recaptcha.google.com/recaptcha/`, `https://www.recaptcha.net/recaptcha/` |

- The sources are added to what the `csp` server configuration sets. The configuration itself does not change, and a policy the operator set to report-only stays report-only.
- A provider's own `scriptUrl` is not added. Adding it would let anyone who can edit a captcha provider allow any script on the sign-in page. A `scriptUrl` outside the fixed list needs the operator to add its source in the `csp` server configuration, or the script is blocked and the client shows its load error.
- The browser loads the Gate page before the flow starts, so the server cannot tell which application the page is for. The sources apply to every Gate page while any active flow uses the provider type, including pages of applications that use no captcha.
- The set of provider types in use is cached. It is refreshed when a flow or a captcha provider is created, updated, or deleted on the node, including through declarative loading, import, and gateway deployment, and at least every 60 seconds, so a change made on another node of a cluster applies within that time.
- The Console policy does not change. A deployment where no flow uses a captcha provider keeps the shipped Gate policy unchanged.

### Room for other providers and bot management services

This section does not add behavior. It records how later work fits the contracts above.

- **Checkbox keys (formerly v2).** The provider's `keyType` and the descriptor's `keyType` select a different client renderer. The verifier skips the score check for keys with no score.
- **Other providers.** A new connection type, a verifier implementation, a default script URL and verify URL, and a fixed list of Content Security Policy sources. The descriptor's `provider` selects the client renderer.
- **Bot management services**, such as a service that decides per visitor whether to challenge. An optional `Assessor` interface next to the verifier returns allow, challenge, or block, with opaque challenge data the engine keeps in `SharedData` and passes back to `Verify`. A third trigger, `provider`, uses it. The service gets client context from a deployment allow-list of request headers and cookies. These additions do not change the contracts in this specification.

### Data model

No configuration database tables change. Failed attempt counters live in the runtime store, in a new namespace, under keys that hold only a keyed hash.

### API

#### Flow execution

`POST /flow/execute` responses gain `additionalData.captcha` on a prompt step, described above. The request is unchanged: the token is an input named `captcha_token`.

#### Flow management

The flow definition accepts the `CaptchaInterceptor` properties described above. MCP flow tools and their schemas describe them.

#### Errors

| Code | Status | Condition |
|---|---|---|
| `ICS-1003` | Reused | A captcha token is missing when required, or fails verification. |
| `FLM-1005` | Reused | A `CaptchaInterceptor` declaration breaks a rule: a mode other than `PRE_NODE`, a scope other than `SELECTED`, a prompt node target, a target the flow runs before its first prompt, a missing or unknown `connectionId`, an unsupported `trigger`, or a second declaration in the flow. The description names the rule, as the other interceptor declaration checks do. A target missing from the graph is reported by the existing `applyTo` check. |

### UI

The create application wizard toggle and the flow builder section are described above. Mockups are listed as an open question.

### Configuration

This specification adds no configuration keys. The verify URL and the script URL are fields of the captcha provider, described in the [captcha provider configuration specification](../connections/captcha-provider-configuration/spec.md). They replace the deployment key `captcha_connection.recaptcha_verify_url`, which is removed.

### Scope exclusions

- Checkbox and invisible reCAPTCHA keys, other providers, and bot management services. See "Room for other providers and bot management services".
- Native iOS, Android, and Flutter SDKs. Score-based web keys do not work in native apps, which need Google's mobile SDKs.
- Locking accounts after failed attempts (#5073).
- Rate limiting by IP address or device.
- Protecting sign-up and recovery from the create application wizard.

## Open questions

1. **Mockups.** The wizard toggle and the flow builder section need mockups in `assets/`.
2. **Re-presenting a prompt.** Confirm how the engine finds "the prompt that led to the node" when several prompts can reach the same executor node. The proposal is the prompt that submitted the current request.
3. **Badge or attribution text.** Decide whether Gate shows the reCAPTCHA badge or hides it and shows the attribution text.
4. **Google key migration.** See the captcha provider configuration specification.

## Requirements

### R1. A flow can protect its sensitive steps

**Requirement:** A flow author can require a valid captcha token before chosen executor nodes run.

**Acceptance criteria:**

- **AC1.1:** Given a flow with a valid `CaptchaInterceptor` declaration on an executor node, when the flow is saved, then it is accepted.
- **AC1.2:** Given a declaration with mode `PRE_REQUEST`, scope `ALL`, or an `applyTo` entry that is a prompt node or a node before the first prompt, such as `START`, when the flow is saved, then it is refused with `FLM-1005`.
- **AC1.3:** Given a declaration with a `connectionId` that names no existing captcha provider, when the flow is saved, then it is refused with `FLM-1005`.
- **AC1.4:** Given a declaration with an unsupported `trigger`, or a flow with two `CaptchaInterceptor` declarations, when the flow is saved, then it is refused with `FLM-1005`.

### R2. The client learns when and how to get a token

**Requirement:** The flow response tells the client when a step needs a captcha token and gives it what it needs to get one, without an extra call.

**Acceptance criteria:**

- **AC2.1:** Given a prompt step whose submit can reach a node with `trigger: always`, when the step is returned, then its `additionalData.captcha` holds the provider, key type, site key, the action of the flow's type, and script URL as JSON.
- **AC2.2:** Given a prompt step whose submit can reach only unprotected nodes, when the step is returned, then its `additionalData` has no `captcha` entry.
- **AC2.4:** Given a flow no request has run yet, when its first submit carries a passing token, then the token is verified and the protected node runs.
- **AC2.3:** Given any response, when it is read, then it does not contain the provider's secret key.
- **AC2.5:** Given an executor node with the check that pauses with a view, a prompt whose submit passes a skipped conditional prompt or a call before a node with the check, or a prompt in a called flow whose submit ends that flow before a node with the check in the calling flow, when the step is returned, then its `additionalData.captcha` holds the challenge.
- **AC2.6:** Given a prompt step whose challenge cannot be read, when the step is returned, then it has no `captcha` entry, routes without the check still work, and a submit to the protected node is refused.

### R3. Tokens are verified strictly

**Requirement:** A protected node runs only after a token passes every check, and the check fails closed.

**Acceptance criteria:**

- **AC3.1:** Given a token Google reports as successful, with the expected action, an allowed hostname, and a score at or above the threshold, when the protected node is reached, then it runs.
- **AC3.2:** Given a token with a score below the threshold, a different action, or a hostname outside a non-empty allow list, when the protected node is reached, then it does not run and the response carries `ICS-1003`.
- **AC3.3:** Given a request with no token, and no token that passed earlier in the request, on a node with `trigger: always`, when the protected node is reached, then it does not run and the response carries `ICS-1003`.
- **AC3.4:** Given Google is unreachable or times out, when the protected node is reached, then it does not run and the response is a server error.
- **AC3.5:** Given a token that was already verified once, when it is sent again, then it fails verification.
- **AC3.6:** Given a failed check, when the response is read, then it does not say which check failed.
- **AC3.7:** Given a submit that runs two nodes with the check, when its token passes at the first, then the second runs without a token when it checks the same connection and action, a check with another connection or action needs its own token, and the next submit needs a new token.

### R4. The check can run only after repeated failures

**Requirement:** A flow author can turn the check on only after repeated failed attempts, without revealing which accounts exist.

**Acceptance criteria:**

- **AC4.1:** Given `trigger: after_failures` with threshold 3, when an identifier has 2 failed attempts in the window, then the next attempt runs without a token.
- **AC4.2:** Given the same setup, when an identifier has 3 failed attempts in the window and the next attempt has no token, then the node does not run and the prompt is shown again with `additionalData.captcha`.
- **AC4.3:** Given an identifier that matches no account, when it fails the same number of times as an identifier that matches an account, then the two get the same responses.
- **AC4.4:** Given a counted identifier, when an attempt completes, then its count is cleared.
- **AC4.5:** Given parallel failed attempts for one identifier, when they finish, then the count equals the number of attempts.
- **AC4.6:** Given a failed attempt, when `failureWindowSeconds` has passed, then it no longer counts.

### R5. Bot detection can be turned on when an application is created

**Requirement:** An administrator can protect the generated sign-in flow while creating an application.

**Acceptance criteria:**

- **AC5.1:** Given the bot detection toggle is on and a provider is chosen, when the application is created, then its sign-in flow declares `CaptchaInterceptor` with `trigger: always` and the chosen provider, on the nodes that check a credential or send a one-time code.
- **AC5.2:** Given exactly one captcha provider exists, when the toggle is turned on, then it is selected.
- **AC5.3:** Given no captcha provider exists, when the toggle is turned on, then the wizard links to creating one and cannot finish with the toggle on until one is chosen.

### R6. The flow builder configures the check and keeps it

**Requirement:** A flow author can configure bot detection in the flow builder, and saving a flow never drops interceptor declarations.

**Acceptance criteria:**

- **AC6.1:** Given a flow with interceptor declarations, when it is opened and saved in the flow builder without changes, then the declarations are unchanged.
- **AC6.2:** Given the bot detection section, when a provider, steps, and trigger are chosen and the flow is saved, then the flow has one matching `CaptchaInterceptor` declaration.
- **AC6.3:** Given a flow with a declaration the section cannot represent, when it is opened, then the section shows it as read-only and saving keeps it.

### R7. Gate and the JavaScript SDKs render the check

**Requirement:** End users complete the check without extra steps in Gate and in applications built with the JavaScript SDKs.

**Acceptance criteria:**

- **AC7.1:** Given a step whose `additionalData.captcha` names a score-based reCAPTCHA key, when the user submits, then the client sends a fresh `captcha_token` obtained with the given site key and action.
- **AC7.2:** Given the reCAPTCHA script cannot load, when the user submits, then the client shows an error and does not submit.
- **AC7.3:** Given a sign-in, sign-up, or recovery flow in Gate with the check on, when a user completes it with a passing score, then they see no extra step.
- **AC7.4:** Given a step whose `additionalData.captcha` has a `scriptUrl`, when the client loads the script, then it loads that URL unchanged.
- **AC7.5:** Given an active flow that uses a `recaptcha` provider, when a Gate page is served, then its policy includes the fixed `recaptcha` sources, and the Console policy does not.
- **AC7.6:** Given no active flow uses a captcha provider, when a Gate page is served, then its policy has no captcha provider sources.
- **AC7.7:** Given a provider whose `scriptUrl` is on a source outside the fixed list, when a Gate page is served, then that source is not in the policy.
- **AC7.8:** Given a flow starts using a provider type that no other flow used, when a Gate page is served on the same node after the flow is saved, then its policy includes that type's sources.

### R8. The default distribution verifies tokens

**Requirement:** The default distribution verifies tokens without an embedding application, and an embedding application can still replace the verifier.

**Acceptance criteria:**

- **AC8.1:** Given a default deployment, when the server starts, then `CaptchaInterceptor` is registered.
- **AC8.2:** Given an application that supplies a verifier through `WithCaptchaValidationProvider`, when a token is checked, then that verifier is called instead of the built-in one.
- **AC8.3:** Given a provider whose `verifyUrl` is set, when a token is checked, then the verifier sends it there.
- **AC8.4:** Given a provider with no `verifyUrl`, when a token is checked, then the verifier sends it to the provider type's default.
- **AC8.5:** Given a provider whose `verifyUrl` host resolves to a private address and `server.allow_private_addresses` is off, when a token is checked, then the call is refused, the protected node does not run, and the response is a server error.

## Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-28 | Initial specification for bot detection in flows with Google reCAPTCHA score-based keys. |
| 0.2 | 2026-11-28 | As implemented for token verification: the verify URL key is `captcha_connection.recaptcha_verify_url` and accepts `http` on a loopback host; declaration errors reuse `FLM-1005` with the rule in the description; reCAPTCHA configuration error codes are server errors; the control plane registers the interceptor. Only the `always` trigger is accepted until failure counting is built. |
| 0.3 | 2026-11-29 | As implemented for client rendering: the challenge travels in `additionalData.captcha` as JSON, because the SDKs pass on only `additionalData`; `captcha_token` is not listed in `data.inputs`; interceptor units carry their interceptor from graph build, so a fresh flow's first submit keeps its token; Gate's loading, error, and recovery behavior; the shipped Gate CSP is enforcing, not report-only. |
| 0.4 | 2026-12-01 | A flow's export and import carry its interceptor declarations, so a flow deployed to a gateway keeps its check. |
| 0.5 | 2026-12-03 | Following design discussion #7180: the challenge carries `scriptUrl`, which the client loads as given; the verify URL and script URL are provider fields, and `captcha_connection.recaptcha_verify_url` is removed; the server adds each provider type's fixed CSP sources to the Gate policy while a flow uses that type. |
| 0.6 | 2026-12-04 | As implemented in the flow engine pull request: the action comes from the flow type, and a flow declares the check at most once; a token that passes covers the other protected nodes of the same request; the challenge search starts at the paused node and continues into the calling flow when a called flow ends; a challenge that cannot be read is left out of the step instead of failing it. |
| 0.7 | 2026-12-07 | Following review of the flow engine pull request: a token that passed covers only checks against the same connection and action; the challenge search follows a skipped node's `onSkip` target and goes into called flows; a check on `START` or another node before the first prompt is refused on save. |
