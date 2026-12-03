# Captcha Provider Configuration Specification

- **Status:** Draft
- **Version:** 0.5
- **Related documents:** [Feature issue #5748](https://github.com/thunder-id/thunderid/issues/5748), [Feature issue #2037](https://github.com/thunder-id/thunderid/issues/2037), [Bot detection specification](../../bot-detection/spec.md), [Design discussion #3004](https://github.com/thunder-id/thunderid/discussions/3004), [Design discussion #7180](https://github.com/thunder-id/thunderid/discussions/7180), [Threat model](threat-model.md)

## Summary

ThunderID has a captcha check in the flow engine, the `CaptchaInterceptor`, but no way to configure the service that verifies a captcha token. The interceptor calls a `CaptchaValidationProvider` that only an application embedding the engine can supply. The default distribution supplies none, so the check is never registered.

This specification adds the **captcha provider**, a stored connection managed at runtime through the connections API, the Console, and declarative files. A provider holds the keys and settings of one captcha service. It is set up once and used by any number of flows, the same way identity providers and SMS and email providers are.

One provider type ships: Google reCAPTCHA with score-based keys (formerly v3), under the vendor name `recaptcha`. The connection model allows more types. Only the types the server implements can be created.

Captcha providers have their own store, following the HTTP connection store. Every provider is owned by exactly one organization unit and can be shared like other connections. A flow refers to a provider by its identifier, so the provider's usages list shows the flows that use it, and a provider cannot be deleted while a flow uses it.

How a flow uses a provider to check sign-in, sign-up, and recovery is described in the [bot detection specification](../../bot-detection/spec.md).

## Architecture

A captcha provider is configured on one path and used on another. The connections service owns how a provider is configured. The captcha connection service owns how it is stored and resolved. The flow engine reads a provider only through the captcha verifier.

```mermaid
flowchart LR
    OPERATOR["Operator<br/>Console, API client,<br/>or declarative file"]

    subgraph THUNDERID["ThunderID"]
        direction TB
        CONN["Connections Service<br/>the recaptcha vendor"]
        CAPSVC["Captcha Connection Service<br/>store and resolve"]
        FLOWMGT["Flow Management<br/>usages"]
        VERIFIER["Captcha Verifier"]
        ENGINE["Flow Engine<br/>CaptchaInterceptor"]
    end

    STORE[("CAPTCHA_CONNECTION<br/>secret key encrypted")]
    GOOGLE["Google reCAPTCHA"]

    OPERATOR -->|"configure a provider"| CONN
    CONN --> CAPSVC
    CAPSVC --> STORE
    CONN -->|"list usages"| FLOWMGT
    ENGINE -->|"verify a token"| VERIFIER
    VERIFIER -->|"resolve by id"| CAPSVC
    VERIFIER -->|"siteverify"| GOOGLE
```

### Component responsibilities

| Component | Responsibility |
|---|---|
| Connections service | Exposes the `recaptcha` vendor under `/connections`, maps API payloads to the captcha connection model, masks the secret key on read, and reports usages and sharing. |
| Captcha connection service | Stores providers, validates them, encrypts the secret key, loads declarative providers, and resolves a provider with its decrypted secret for one verification. |
| Flow management | Reports the flows that reference a provider, so the provider's usages list is complete and deletion is restricted. |
| Captcha verifier | Turns a token and a provider identifier into a verdict. Described in the bot detection specification. |

## Detailed design

### Captcha providers as connections

A captcha provider is a connection in the new category `captcha-provider`. The category appears in the flat connection list, its filter, and the Console's category chips.

- The vendor name is `recaptcha`. It is the path segment under `/connections` and the `type` in the flat list and in declarative documents.
- The vendor is listed by `GET /connections/meta`, so a console offers only the provider types the server implements. A type that is planned but not implemented is not listed and cannot be created.
- A provider is owned by one organization unit, named in `ouId` on create. The owner cannot change on update.
- A provider is shared through the same sharing policy routes as every other connection vendor.

Captcha providers get their own store package, `internal/connection/captchaconnection`, laid out like `internal/connection/httpconnection`: a model, a database store, a file-based store for declarative providers, a composite store over both, and a service. They do not reuse the identity provider or notification sender stores, because a captcha provider is neither. The `captcha_connection.store` configuration key selects the store, as described under Configuration.

### reCAPTCHA provider configuration

| Field | Required | Secret | Contract |
|---|---|---|---|
| `name` | Yes | No | Unique per deployment, like other connection names. |
| `description` | No | No | Free text. |
| `ouId` | Yes on create | No | The owning organization unit. Immutable. |
| `siteKey` | Yes | No | The public key a page uses to load reCAPTCHA. Sent to clients. |
| `secretKey` | Yes on create | Yes | The private key the server sends to Google. Encrypted at rest and masked on read. |
| `keyType` | No | No | The kind of key. `score` is the only accepted value and the default. |
| `scoreThreshold` | No | No | The lowest score that passes, from `0.0` to `1.0`. Default `0.5`. |
| `allowedHostnames` | No | No | Hostnames a token may have been solved on. Empty means the hostname is not checked by ThunderID and Google's domain list on the key applies. |
| `scriptUrl` | No | No | The script a client loads to get a token. Default `https://www.google.com/recaptcha/api.js`. Sent to clients. |
| `verifyUrl` | No | No | Where the verifier sends tokens with the secret key. Default `https://www.google.com/recaptcha/api/siteverify`. |

`keyType` exists so that checkbox keys (formerly v2) can be added later without changing the model. A request that names any other value is refused.

`allowedHostnames` matters when the key's domain list in the Google admin console is turned off, for example to support apps. Each entry is a hostname without a scheme, port, or path. Matching is exact and case-insensitive.

`scriptUrl` and `verifyUrl` let a provider use another network than `google.com`, for example `https://www.recaptcha.net/recaptcha/api.js` and `https://www.recaptcha.net/recaptcha/api/siteverify` for users or servers where `google.com` is not reachable. They are provider fields, not deployment settings, so organization units in one deployment can use different networks, and the URLs travel with the provider on export and deployment.

- An omitted URL is not stored. The default applies, and a read leaves the field out, so a later change of the default reaches every provider that did not set it.
- The server adds the client parameters to `scriptUrl`, such as `render=<siteKey>`, before sending it to clients. Clients load the URL as given and do not build it.
- The Gate Content Security Policy allows each provider type's standard sources automatically, as the bot detection specification describes. A `scriptUrl` on another source also needs the operator to add that source to the policy, or the browser blocks the script.
- `verifyUrl` receives the secret key on every verification, so changing it requires the secret key again, as the secret key lifecycle below describes.

#### Validation

- `siteKey` and `secretKey` are non-empty strings with no surrounding whitespace.
- `scoreThreshold` is a number from `0.0` to `1.0`, inclusive.
- `allowedHostnames` entries are valid hostnames. Duplicates are refused.
- `scriptUrl` and `verifyUrl` are absolute URLs with a host, at most 2048 characters, with no whitespace, user information, query, or fragment.
- `scriptUrl` is an `https` URL. `verifyUrl` is an `https` URL, or an `http` URL on a loopback host (`localhost`, `127.0.0.1`, `::1`), whose traffic never leaves the machine. The outbound client refuses loopback addresses unless the deployment turns on `server.allow_private_addresses`, so a loopback verify URL works only where the operator allows it, such as a test setup with a local mock.
- A failed rule is reported as an invalid request naming the rule.

#### Secret key lifecycle

- On create, `secretKey` is required.
- On update, an omitted `secretKey`, or the mask value, keeps the stored secret while `siteKey` is unchanged.
- An update that changes `siteKey` must supply `secretKey` again. A Google secret belongs to one site key, so carrying the old secret over would pair it with the wrong key.
- An update that changes `verifyUrl`, including setting or clearing it, must supply `secretKey` again. Otherwise an actor who can update the provider but cannot read the secret could point `verifyUrl` at a server they control and receive the secret on the next verification.
- The secret is decrypted only when the verifier resolves the provider for one verification. A resolved provider is never stored, cached, or logged.

### Resolving a provider for verification

The captcha connection service exposes `ResolveCaptchaConnection(ctx, id)` to the verifier. It returns the provider type, site key, decrypted secret key, key type, score threshold, allowed hostnames, and the script and verify URLs with defaults applied.

- A provider that does not exist returns a not-found result. The verifier treats that as a configuration error, described in the bot detection specification.
- A provider is resolved on every verification, so an update or deletion takes effect on the next check without a restart.

### Usages

A flow references a provider in the properties of a `CaptchaInterceptor` declaration:

```json
{
  "name": "CaptchaInterceptor",
  "mode": "PRE_NODE",
  "scope": "SELECTED",
  "applyTo": ["basic_auth"],
  "properties": { "connectionId": "<provider id>" }
}
```

- `resourcedependency` gains the resource type `captchaConnection`.
- The flow management dependency provider answers it by reading the `interceptors` of every active flow and matching `properties.connectionId` on `CaptchaInterceptor` declarations. Today it only reads node properties, so this is a new path.
- Each referencing flow is reported once, with behavior `restrict` on delete.
- `GET /connections/recaptcha/{id}/usages` returns these flows. Deleting a provider that has usages is refused and the usages are returned.

### Declarative configuration and export

A connection document of type `recaptcha` carries `siteKey`, `secretKey`, `keyType`, `scoreThreshold`, `allowedHostnames`, `scriptUrl`, and `verifyUrl`, plus the common `id`, `name`, `description`, and `ouId` or `ouHandle`.

- A document names its owner with `ouId` or `ouHandle`, with the same resolution and refusal rules as other connection documents.
- A provider loaded from a file is read-only through the API.
- On export, `secretKey` is written as a template variable, not as its value. An empty secret is left out.
- Declarative and runtime providers can exist together. The composite store lists both, and an identifier or name that exists in both is refused at load.
- An export of all connections leaves out providers loaded from files. An exported provider carries its sharing policies.
- On import, a provider keeps the document's `id`, so flows that refer to it still resolve. Providers are imported before flows.
- An import that updates an existing provider keeps the stored secret key when the document leaves `secretKey` out, under the same rule as an update through the API: a changed `siteKey` or `verifyUrl` needs the secret key again.
- A dry-run import runs the same validation and owner checks as a real one and writes nothing.
- On a control plane, every create or update of a provider hands its secret key to the value capture, under the name its export refers to, so a gateway the configuration is deployed to can fill the reference.

### Data model

Captcha providers are stored in a new table in the configuration database, with the same shape as `HTTP_CONNECTION`.

```sql
CREATE TABLE "CAPTCHA_CONNECTION" (
    DEPLOYMENT_ID VARCHAR(255) NOT NULL,
    ID            VARCHAR(36) NOT NULL,
    NAME          VARCHAR(255) NOT NULL,
    DESCRIPTION   VARCHAR(500),
    OU_ID         VARCHAR(36) NOT NULL,
    TYPE          VARCHAR(50) NOT NULL,
    PROPERTIES    JSONB NOT NULL,
    CREATED_AT    TIMESTAMPTZ DEFAULT NOW(),
    UPDATED_AT    TIMESTAMPTZ DEFAULT NOW(),
    PRIMARY KEY (DEPLOYMENT_ID, ID)
);

CREATE UNIQUE INDEX idx_captcha_connection_name_deployment
    ON "CAPTCHA_CONNECTION" (DEPLOYMENT_ID, NAME);
```

SQLite uses the matching types, following `HTTP_CONNECTION` in `dbscripts/configdb/sqlite.sql`. `TYPE` holds the vendor, `recaptcha`, so later provider types share the table.

| Property key | Secret | Contract |
|---|---|---|
| `site_key` | No | The site key. |
| `secret_key` | Yes | The secret key, encrypted, as a property object that marks it secret. |
| `key_type` | No | `score`. Written even when defaulted. |
| `score_threshold` | No | JSON number, for example `0.5`. Written even when defaulted. |
| `allowed_hostnames` | No | JSON array of lower-case hostnames. Absent when empty. |
| `script_url` | No | The script URL. Absent when not set. |
| `verify_url` | No | The verify URL. Absent when not set. |

### API

#### Vendor metadata

`GET /connections/meta` lists `recaptcha` with an empty authentication method list. A captcha provider has no outbound authentication choice: its secret key is a fixed field.

#### Provider endpoints

| Endpoint | Behavior |
|---|---|
| `GET /connections?category=captcha-provider` | List captcha providers in the flat connection list. |
| `GET /connections/recaptcha` | List reCAPTCHA providers. |
| `POST /connections/recaptcha` | Create a provider. The body names its organization unit in `ouId`. |
| `GET /connections/recaptcha/{id}` | Read a provider with the secret key masked. |
| `PUT /connections/recaptcha/{id}` | Replace a provider. Secret key carry-over follows the lifecycle rules above. |
| `DELETE /connections/recaptcha/{id}` | Delete a provider. Refused while it has usages. |
| `GET /connections/recaptcha/{id}/usages` | List the flows that reference the provider. |
| Sharing policy routes under `/connections/recaptcha/{id}` | Same as other connection vendors. |

Request body:

```json
{
  "name": "Public sign-in protection",
  "description": "Score-based key for the customer portal",
  "ouId": "<organization unit id>",
  "siteKey": "<site key>",
  "secretKey": "<secret key>",
  "keyType": "score",
  "scoreThreshold": 0.5,
  "allowedHostnames": ["login.example.com"]
}
```

A response carries the same fields plus `id`, `type`, and `isOwnedByOU` on read, with `secretKey` masked.

Existing connections API authorization applies. The MCP connection tools cover the new vendor the same way they cover HTTP connections.

#### Errors

Every code is new. The HTTP connection vendor's codes for the same conditions name HTTP connections in their messages, so captcha providers have their own.

| Code | HTTP status | Condition |
|---|---|---|
| `CON-1042` | 404 | No captcha provider exists for the identifier. |
| `CON-1043` | 409 | Another captcha provider has the same name, or the identifier is taken. |
| `CON-1044` | 400 | `name` is missing or longer than 255 characters. |
| `CON-1045` | 400 | `description` is longer than 500 characters. |
| `CON-1046` | 400 | `siteKey` is missing, longer than 255 characters, or contains whitespace. |
| `CON-1047` | 400 | `secretKey` is missing on create, is the mask on create, or contains whitespace. |
| `CON-1048` | 400 | `keyType` names a key type this deployment does not support. |
| `CON-1049` | 400 | `scoreThreshold` is outside `0.0` to `1.0`. |
| `CON-1050` | 400 | An `allowedHostnames` entry is not a valid hostname, or is repeated. |
| `CON-1051` | 400 | An update changes `siteKey` or `verifyUrl` without supplying `secretKey`. |
| `CON-1052` | 409 | The provider cannot be deleted because flows use it. |
| `CON-1053` | 400 | Database and declarative providers together exceed the composite-mode record limit. |
| `CON-1054` | 400 | `ouId` names no existing organization unit. |
| `CON-1055` | 400 | An update names a different organization unit than the provider has. |
| `CON-1056` | 400 | A create names no organization unit. |
| `CON-1057` | 400 | `scriptUrl` is not an absolute `https` URL with a host, is longer than 2048 characters, or has user information, a query, or a fragment. |
| `CON-1058` | 400 | `verifyUrl` is not an absolute `https` URL with a host, or an `http` URL on a loopback host, is longer than 2048 characters, or has user information, a query, or a fragment. |

### UI

#### Listing providers

The connections list gains a "Captcha" category chip. Captcha providers show the Google reCAPTCHA logo and name.

#### Creating a provider

"Google reCAPTCHA" is a branded vendor tile in the create flow, under the Captcha category. The form has:

- Name and description.
- Site key, a text field.
- Secret key, a secret field.
- Score threshold, a number field from 0.0 to 1.0 in steps of 0.1, defaulting to 0.5, with help text explaining that a higher value blocks more traffic.
- Allowed hostnames, an optional list field, with help text explaining when it is needed.
- Script URL and verify URL, optional text fields under an "Advanced" section, showing the defaults as placeholders, with help text about `www.recaptcha.net` and the Content Security Policy.

The key type is not shown while `score` is the only accepted value.

#### Editing a provider

The edit page shows the same fields. The secret key is masked. Changing the site key or the verify URL clears the secret key field and marks it required.

The page shows the usages section, so an operator sees which flows use the provider before changing or deleting it. The delete dialog lists the usages and blocks deletion while any exist.

Mockups for these screens are listed as an open question.

### Configuration

| Key | Default | Level | Contract |
|---|---|---|---|
| `captcha_connection.store` | Follows `declarative_resources.enabled` | Deployment | `mutable`, `declarative`, or `composite`, matching the other connection stores. Any other value stops the server at startup. |

### Scope exclusions

- Checkbox and invisible reCAPTCHA keys (formerly v2). The `keyType` field leaves room for them.
- Other providers, for example hCaptcha or Cloudflare Turnstile.
- The reCAPTCHA Enterprise assessment API. See the open questions.
- Using a provider in a flow. See the bot detection specification.

## Open questions

1. **Mockups.** The list, create, and edit screens need mockups in `assets/` before this specification is accepted.
2. **Google key migration.** Google is moving reCAPTCHA keys into Google Cloud projects. Confirm that a migrated score-based key still works with the `siteverify` endpoint and its secret key. If it does not, the provider needs a Google Cloud project ID and API key instead of a secret key, and the verifier calls the assessment API.

## Requirements

### R1. Captcha providers managed at runtime

**Requirement:** An operator can create, read, update, and delete captcha providers through the Console and the connections API, without a restart.

**Acceptance criteria:**

- **AC1.1:** Given an authorized operator, when a `recaptcha` provider is created with a name, organization unit, site key, and secret key, then it is stored and can be used by a flow without a restart.
- **AC1.2:** Given a stored provider, when providers are listed with `category=captcha-provider`, then it appears with type `recaptcha` and category `captcha-provider`.
- **AC1.3:** Given a stored provider, when it is updated, then the next verification uses the new settings without a restart.
- **AC1.4:** Given a create request with no `ouId`, when it is submitted, then it is refused and nothing is stored.
- **AC1.5:** Given a stored provider, when an update names a different organization unit, then it is refused.

### R2. Only implemented provider types can be created

**Requirement:** The server lists and accepts only the captcha provider types and key types it implements.

**Acceptance criteria:**

- **AC2.1:** Given the vendor metadata endpoint, when it is called, then `recaptcha` is listed and no unimplemented captcha type is listed.
- **AC2.2:** Given a create or update request with a `keyType` other than `score`, when it is submitted, then it is refused with `CON-1048`.
- **AC2.3:** Given a create request with no `keyType`, when it is submitted, then the provider is stored with `keyType` `score`.

### R3. Secret key protected

**Requirement:** A provider's secret key is encrypted at rest, never returned in plain text, and never paired with the wrong site key.

**Acceptance criteria:**

- **AC3.1:** Given a stored provider, when it is read through the API or listed, then `secretKey` is masked.
- **AC3.2:** Given a stored provider, when the `PROPERTIES` column is read from the database, then the secret key value is encrypted.
- **AC3.3:** Given an update that omits `secretKey` and keeps `siteKey`, when it is submitted, then the stored secret key is kept.
- **AC3.4:** Given an update that changes `siteKey` and omits `secretKey`, when it is submitted, then it is refused with `CON-1051`.
- **AC3.5:** Given a provider is exported, when the export is read, then the secret key appears as a template variable and not as its value.
- **AC3.6:** Given an update that changes `verifyUrl` and omits `secretKey`, when it is submitted, then it is refused with `CON-1051`.

### R4. Settings validated where they are configured

**Requirement:** Invalid provider settings are refused when the provider is created or updated.

**Acceptance criteria:**

- **AC4.1:** Given a request with `scoreThreshold` below `0.0` or above `1.0`, when it is submitted, then it is refused with `CON-1049`.
- **AC4.2:** Given a request with an `allowedHostnames` entry that has a scheme, port, or path, or that repeats another entry, when it is submitted, then it is refused with `CON-1050`.
- **AC4.3:** Given a request with no `scoreThreshold`, when it is submitted, then the provider is stored with `0.5`.
- **AC4.4:** Given a request with an `http` `scriptUrl`, an `http` `verifyUrl` on a host that is not a loopback host, or either URL with a query or fragment, when it is submitted, then it is refused with `CON-1057` or `CON-1058`.
- **AC4.5:** Given a provider with no `scriptUrl` or `verifyUrl`, when it is read, then the fields are absent, and when it is resolved, then the defaults apply.

### R5. Usages shown and deletion restricted

**Requirement:** An operator can see which flows use a provider, and a provider in use cannot be deleted.

**Acceptance criteria:**

- **AC5.1:** Given an active flow with a `CaptchaInterceptor` declaration whose `properties.connectionId` names a provider, when the provider's usages are listed, then the flow is listed once.
- **AC5.2:** Given a provider with usages, when deletion is attempted, then it is refused and the usages are returned.
- **AC5.3:** Given a provider with no usages, when it is deleted, then it is removed.
- **AC5.4:** Given a provider's edit page in the Console, when it loads, then the usages section lists the flows that use it.

### R6. Declarative parity

**Requirement:** A captcha provider can be defined in a declarative file, alone or together with providers created at runtime.

**Acceptance criteria:**

- **AC6.1:** Given a connection document of type `recaptcha` with an owner, when the server starts, then the provider exists and is read-only through the API.
- **AC6.2:** Given a declarative provider and a runtime provider, when providers are listed, then both appear.
- **AC6.3:** Given a declarative provider with the same identifier or name as a runtime provider, when the server starts, then loading fails and names the conflict.
- **AC6.4:** Given a runtime provider, when it is exported and the export is loaded on another deployment with the template variable supplied, then an equivalent provider exists.

## Change log

| Version | Date | Change |
|---|---|---|
| 0.1 | 2026-11-28 | Initial specification for captcha providers as connections, with Google reCAPTCHA score-based keys as the first provider type. |
| 0.2 | 2026-11-28 | Captcha providers have their own error codes, `CON-1042` to `CON-1056`, instead of reusing the HTTP connection codes. The store package is `captchaconnection`, the store mode key is `captcha_connection.store`, and the score threshold is stored as a JSON number. |
| 0.3 | 2026-12-01 | Import, dry-run import, and gateway deployment of captcha providers: the document `id` is kept, an omitted secret key is kept on update, declared providers are left out of a full export, and the secret key is captured for gateways. |
| 0.4 | 2026-12-03 | Following design discussion #7180, a provider has optional `scriptUrl` and `verifyUrl` fields, replacing the deployment-level verify URL. `verifyUrl` keeps the loopback `http` exception of the old setting. A changed `verifyUrl` needs the secret key again. New codes `CON-1057` and `CON-1058`. |
| 0.5 | 2026-12-04 | A captcha interceptor declaration names only the provider. The action comes from the flow type, as the bot detection specification describes. |
