**[한국어](Proposal-ko)**

Document **Technical proposal** · Version **0.4 draft** · Revised **2026-12-15** · Status **For review**

# AgentGW (Agent Gateway)

> An open-source gateway that makes agent AAA common across services, and the interface it implements, **ACI (Agent Connect Interface)**. ACI defines a single connection protocol that combines existing industry-standard specifications on top of MCP to provide the authentication, authorization and billing (AAA) an AI agent needs when it uses services such as shopping or reservations on a user's behalf.

## 01. Summary

Agent services like Pickle have shown that users want to hand tasks to agents. Today, agents operate or scrape human-facing screens on the user's behalf, so service providers block them over load, fraud, and liability concerns.

**ACI is a specification that opens an official channel instead of blocking.** It creates no new protocol. It combines the following.

- **Connection:** MCP (the tool-calling standard)
- **Authentication:** HTTP message signatures for agent identity (RFC 9421), OAuth 2.1 for user authentication
- **Authorization:** per-operation scopes + amount and count limits (RFC 9396) + delegation chains (RFC 8693) + re-approval for high-risk operations (CIBA)
- **Billing:** per-call metering records + payment adapters (AP2, ACP, card-network agent tokens, Korean PGs)
- **Audit:** a signed receipt for every state-changing operation, with a hash chain to detect deletion and insertion

A service provider places an **AgentGW** in front of its existing API and adopts ACI in stages (identification → lookup → transaction → settlement).

> **What changed in v0.4:** The reference implementation is now called **AgentGW** and is released under the MIT license. ACI remains the interface specification; protocol identifiers are unchanged. See the [change log](#23-change-log).

> **What changed in v0.3:** Added a diagram of the overall structure and request processing flow ([chapter 17](#17-software-stack-and-processing-flow)), an [installation guide](#18-installation-guide), and an [integration guide](#19-integration-guide). Also reflected signing of key directory responses, a ban on re-executing requests that failed with an unknown outcome, per-delegation limit calculation, and an optional installable admin console.

> **What changed in v0.2:** Added the link between tools and scopes (manifest `tools`), request body signing and replay prevention, idempotency keys for state-changing operations, standard error responses, permission revocation, agent registration and trust rules, receipt verification keys and the hash chain, a security threat model, and the gateway structure (FastAPI + Rust). See the [change log](#23-change-log) for details.

> **To be verified:** The status of the external standards cited in this document reflects mid-2026. Before finalizing, re-check the latest version and progress of each standard.

## 02. Background and problem

### The door Pickle opened

Agent services search, compare, book, and pay on the user's behalf. This is convenient for users, but under the current approach, service providers cannot see three things: **who** is making the request (which user, which agent), **what it is allowed to do**, and **who pays for it**. So service providers block first.

### Finance walked the same path first

| Stage | Finance (2010s) | AI agents (now) |
|---|---|---|
| Who opened the door | Scraping by fintech apps | Proxy access by agents such as Pickle |
| Reaction | Banks blocked it; security and liability disputes | Service provider fatigue and blocking |
| Resolution | Open banking → MyData: standard APIs, consent scopes, per-call fees, supervision | **ACI: MCP + a bundle of authentication, authorization, and billing standards** |

Finance ended up banning scraping and allowing only standard APIs. Agents will likely follow the same course, and if so, it is better to shape the rules together early.

### Why a common specification

Connection methods have converged on MCP, but authentication, authorization, and billing still differ from service to service. Even for payments alone, Google AP2, OpenAI/Stripe ACP, Visa and Mastercard agent tokens, and Coinbase x402 compete. It is hard for a service provider to attach each of these one by one, and hard for an agent operator to cope with a different method for every service. ACI fixes this combination as **a single profile** to reduce integration cost on both sides.

## 03. Design principles

| Principle | Meaning |
|---|---|
| Do not invent new things | ACI is defined as an extension profile of MCP, and each layer uses IETF, OpenID, and industry specifications that are already in use, as they are. What ACI newly defines is only the manifest, scope names, the receipt format, and error codes. |
| As easy as MCP | Those who have already built an MCP server should be able to attach with a few lines of configuration and a gateway. An official SDK and a reference gateway are provided together. |
| Staged adoption | It is designed so that identification alone is already meaningful. Payment is not required all at once. |
| Payment neutrality | It is not tied to any particular payment protocol. Payments are received through adapters, and ACI standardizes only "what was approved". |
| User sovereignty | The user grants permissions and can revoke them at any time. The riskier the operation, the more the user approves it directly. |
| Provable after the fact | For every state-changing operation, both sides must be able to prove who did what, with what, and based on which approval. |
| Deny by default, fail closed | A tool not declared in the manifest is not opened. If the gateway cannot verify the signature, token, or limits (for example, a key lookup failure), it denies the request instead of letting it through. |

## 04. Layered architecture

ACI consists of six layers. The middle transport layer is MCP, and the other layers operate before and after MCP calls.

- **Discovery**: The service declares the tools it opens to agents, the required authentication level, pricing, and limits.<br>`/.well-known/aci.json` `RFC 9728` `RFC 8414`
- **Transport**: Listing and calling tools. Existing MCP servers are used as they are.<br>`MCP` `Streamable HTTP` `A2A (agent to agent, optional)`
- **Authentication**: It verifies separately who the requesting **agent** is (signature) and who the **user** it acts for is (OAuth).<br>`RFC 9421 message signatures` `RFC 9530 Content-Digest` `Web Bot Auth` `OAuth 2.1 + PKCE` `Client ID Metadata Document`
- **Authorization**: Per-operation scopes, amount, count, and period limits, permission narrowing when passing to a sub-agent, and re-approval for high-risk operations.<br>`aci:* scopes` `RFC 9396 RAR` `RFC 8693 token exchange` `RFC 9449 DPoP` `OpenID CIBA` `RFC 9470 step-up` `RFC 7009 revocation`
- **Billing (Accounting)**: Per-call metering records and transaction payments. Payment protocols are received through adapters.<br>`ACI usage records` `AP2` `ACP` `Card-network agent tokens` `Korean PGs` `x402 (optional)`
- **Audit**: A signed receipt kept by both sides for each state-changing operation. It is the basis for disputes, refunds, and settlement.<br>`ACI Receipt (JWS)` `RFC 7515` `Hash chain`

*The chips in each layer are the standards adopted. What ACI newly defines is the manifest, the `aci:*` scopes, the receipt format, and error codes.*

## 05. Discovery: service manifest

A service places its manifest at `/.well-known/aci.json`. From this single file, an agent can learn the MCP address, the authorization server, the risk level and pricing per scope, rate limits, and terms. Authorization server information points to the RFC 9728 resource metadata that the MCP authorization specification uses, so it is not defined twice.

```json
{
  "aci_version": "0.2",
  "service": { "name": "Example Restaurant", "operator": "example.co.kr" },
  "mcp": {
    "endpoint": "https://api.example.co.kr/mcp",
    "transport": "streamable-http"
  },
  "identity": {
    "agent_auth": ["http-message-signatures"],
    "signature": {
      "alg": ["ed25519"],
      "required_components": ["@method", "@authority", "@path", "signature-agent", "content-digest"],
      "max_age_s": 60
    },
    "registered_agents_only": true,
    "agent_registration": "https://example.co.kr/aci/agents"
  },
  "authorization": {
    "resource_metadata": "https://api.example.co.kr/.well-known/oauth-protected-resource",
    "scopes": {
      "aci:read":     { "risk": "low" },
      "aci:reserve":  { "risk": "medium", "consent": "per-session" },
      "aci:purchase": { "risk": "high",   "consent": "per-transaction", "step_up": "ciba" },
      "aci:cancel":   { "risk": "medium", "consent": "per-transaction" }
    }
  },
  "tools": {
    "reservation.search": { "scope": "aci:read" },
    "reservation.update": { "scope": "aci:reserve",  "mutating": true },
    "reservation.create": { "scope": "aci:purchase", "mutating": true,
                            "amount": { "value": "/deposit", "currency": "KRW" } },
    "reservation.cancel": { "scope": "aci:cancel",   "mutating": true }
  },
  "accounting": {
    "metering": { "unit": "tool_call", "price_krw": { "aci:read": 0, "aci:reserve": 50 } },
    "payment_adapters": ["ap2", "acp", "kr-pg"]
  },
  "receipts": {
    "format": "jws",
    "alg": "EdDSA",
    "jwks_uri": "https://api.example.co.kr/.well-known/aci-receipt-keys.json",
    "retention_days": 1825
  },
  "limits": { "rpm_per_agent": 600, "rpm_per_user": 30 },
  "terms": "https://example.co.kr/aci-terms"
}
```

*These are example values. Field names and which fields are required will be finalized in v0.5.*

### Linking tools and scopes

v0.1 had no place to state which scope each MCP tool requires, so the gateway had no basis for checking calls. v0.2 adds a `tools` entry.

- `scope`: the scope required to call this tool. The gateway does not open a tool that is not in `tools` (deny by default). The `tools/list` response also shows only the tools that the token's scopes allow it to call.
- `mutating`: a tool that changes state. It becomes subject to idempotency keys and signed receipts.
- `amount`: a JSON Pointer (RFC 6901) that extracts the amount from the arguments. The gateway compares this value with the token's amount limit and records it in the receipt.

MCP tool annotations (`readOnlyHint`, `destructiveHint`, and so on) are only hints that the server gives about itself, so they are not used as a basis for authorization decisions. The basis is the manifest the service publishes.

The gateway validates tool arguments against that tool's input schema and rejects undeclared arguments. Otherwise, an agent could slip in parameters such as `user_id` or `price` that the service never meant to expose. For the same reason, MCP features other than tools (`resources/*`, `prompts/*`, and so on) are opened only if the manifest assigns them a scope.

### Versions and caching

An agent states the specification version it uses by sending an `ACI-Version: 0.2` header with the request. If the gateway does not support that version, it rejects the request together with a list of supported versions. Compatibility between versions is not guaranteed before v1.0. The manifest is served over HTTPS only and states its cache duration with `Cache-Control`. Agents follow it but re-read the manifest at least every 24 hours.

## 06. Authentication: agents and users

ACI splits identity in two. A service must know both in order to block, rate-limit, bill, and assign liability.

| Category | What is verified | Method |
|---|---|---|
| Agent identity | Which agent of which operator sent the request | HTTP message signatures (RFC 9421) on every request. The public key is published in a key directory on the operator's domain (the Web Bot Auth approach). OAuth client registration is replaced by a Client ID Metadata Document, so agents connect without prior registration |
| User identity | Whom the agent acts for | OAuth 2.1 authorization code + PKCE. The service's existing member login is used as is. For operations that require identity verification, the authorization server performs step-up authentication with identity verification (such as PASS) |

```http
POST /mcp HTTP/1.1
Host: api.example.co.kr
ACI-Version: 0.2
Authorization: DPoP eyJhbGciOiJFUzI1NiIs...
DPoP: eyJ0eXAiOiJkcG9wK2p3dCIs...
Idempotency-Key: "7c0f3a52-1d2e-4c55-9f1e-5b8a2d7e0c11"
Content-Type: application/json
Content-Digest: sha-256=:X48E9qOokqqrvdts8nOJRJN3OWDUoyWxBf7kbu9DBPE=:
Signature-Agent: "https://agent.example/.well-known/http-message-signatures-directory"
Signature-Input: sig1=("@method" "@authority" "@path" "signature-agent" "content-digest");\
  created=1765180800;expires=1765180860;nonce="b3k2pqx9";\
  keyid="poqkLGiymh_W0uP6PZFw-dvez3QJT5SolqXBCW38r0U";alg="ed25519";tag="web-bot-auth"
Signature: sig1=:jdq0SqOwHdyHr9+r5jw3iYZH6aNGKijYp/EstF4RQTQdi5N5YYKrD+mCT1HA1nZDsi6nJKuHxUi/5Syv3rLGBA==:
```

*The agent signature (Signature-*) and the user token (Authorization, DPoP) travel together in a single request. Since v0.2, the body digest (Content-Digest) is also a signed component.*

### Request signing rules

| Item | Rule | Reason |
|---|---|---|
| Signed components | `@method`, `@authority`, `@path`, and `signature-agent` are required. If there is a body, `content-digest` (RFC 9530) is also required, and the gateway recomputes the body digest itself and compares it. If `Authorization` and `DPoP` headers are present, they are also signed components. | v0.1 did not sign the body, so the signature stayed valid even if the `tools/call` arguments (such as the amount) were altered in transit. If the user token is not bound to the signature, someone else's token could be attached to an intercepted agent signature and reused. |
| Target service binding | The gateway computes `@authority` from its own public address, not from the request's Host header. | Blocks the attack of taking a signed request sent to another service and replaying it to this one |
| Validity window | `created` must be within ±60 seconds of the gateway's clock. `expires` is recommended. | Blocks reuse of old signatures |
| Replay prevention | `nonce` is required on every request. The gateway remembers nonces for the validity window and rejects a value that appears again. | Blocks the attack of resending a signed payment request as is |
| Algorithm | Ed25519 is required to implement. `keyid` is the JWK thumbprint (RFC 7638) of the public key. | Matches Web Bot Auth convention and prevents key identifier collisions |

### Agent registration and trust

A signature proves only "which operator's key this is", not whether that operator can be trusted. v0.2 sets the following.

- **Registration:** A service with `registered_agents_only` maintains a list of key directory addresses of the operators it allows. An operator registers its business information, contact details, country of personal data processing, and key directory address at the `agent_registration` address, and agrees to the terms. Ownership of the domain is proven by publishing the key directory on that domain.
- **Key directory lookup:** The gateway looks up only HTTPS addresses, rejects private and loopback address ranges (SSRF prevention), limits response size (64KiB) and time (3 seconds), and caches for at most 1 hour. If a lookup fails, it uses the cached key, and if there is no cache either, it denies the request.
- **Directory response signing:** A key directory response carries, for each key listed in the directory, a signature made with that key (`"@authority";req`, `tag="http-message-signatures-directory"`, expiry time required). The gateway accepts only keys whose response signature verifies, and the cache never outlives the signature's expiry time. This is to prevent the host that serves the directory, or an intermediate cache, from inserting a key the operator does not hold (Web Bot Auth directory draft).
- **Key rotation and revocation:** An operator first publishes the new key in the directory, switches over, and then removes the old key. If a key is leaked, it is removed from the directory immediately and added to the joint revocation list run by the working group.
- **Joint registry (under review):** To reduce the cost of each service vetting operators separately, a registry of operators verified by the working group will be considered through v0.5.

### User identifiers

Services are recommended to issue a different user identifier (an OpenID Connect pairwise identifier) for each agent operator. This is to prevent operators from comparing identifiers to track a single user across multiple services.

## 07. Authorization: scope, limits and delegation

### Standard scopes

| Scope | Permitted operations | Risk | User approval |
|---|---|---|---|
| `aci:read` | Search; look up inventory, prices, and available reservation times | Low | Once at first connection |
| `aci:reserve` | Create and change reservations (no payment) | Medium | Per session |
| `aci:purchase` | Orders and reservation deposits that involve payment | High | Re-approval for every transaction |
| `aci:cancel` | Cancellation and refund requests | Medium | Per transaction |
| `aci:profile` | Reading member information such as shipping address and contact details | Medium | Consent per item |

A service may add sub-scopes suited to its industry (for example, `aci:reserve:table`), but it cannot change the meaning of the five above. This way, agents do not have to build a different consent screen for each service.

The manifest's `consent` value is one of the following four. v0.1 did not define what "per session" meant, so v0.2 defines it.

| Value | Meaning |
|---|---|
| `once` | Consent given once at first connection stays in effect until revoked |
| `per-session` | One consent is bound to one authorization (including its refresh token) and lasts at most 24 hours |
| `per-transaction` | The user re-approves for every call (CIBA or the service's approval screen) |
| `per-item` | Consent for each item of member information (`aci:profile`) |

### Amount, count, and period limits

Scopes alone cannot express conditions such as "up to 50,000 won, this week, only once". ACI carries limits in the token using RFC 9396 Rich Authorization Requests.

```bash
"authorization_details": [{
  "type": "aci_purchase",
  "actions": ["reserve", "pay_deposit"],
  "merchant": "example.co.kr",
  "max_amount": { "currency": "KRW", "value": 50000 },
  "valid_until": "2026-12-24T23:59:59+09:00",
  "max_uses": 1
}]
```

The gateway enforces the limits. It extracts the amount from the call arguments using the `amount` path in the manifest's `tools` and compares it with `max_amount`, and it records the number of uses per token (`jti`) and rejects the call once `max_uses` is exceeded. If you run multiple gateways, this usage record must be kept in a shared store.

### Delegation chain

When work passes from user → agent → sub-agent, a new token is obtained through RFC 8693 token exchange, and permissions can only be passed on **equal or narrower**. The delegation path is left in the token's `act` claim so the service can trace it all the way. The token is bound to the agent's key with DPoP (RFC 9449), so even if stolen it cannot be used elsewhere.

```json
{
  "sub": "user-8f2c",
  "aud": "https://api.example.co.kr/mcp",
  "scope": "aci:read aci:reserve",
  "act": {
    "sub": "agent:planner@agent.example",
    "act": { "sub": "agent:booking@agent.example" }
  },
  "cnf": { "jkt": "0ZcOCORZNYy-DWpqq30jZyJGHTN0d2HglBV3uiguA4I" },
  "exp": 1765184400
}
```

### Re-approval for high-risk operations

For high-risk operations such as `aci:purchase`, the user is asked again just before execution even if a token exists. Using OpenID CIBA, a push such as "Approve the 30,000 won deposit payment for Example Restaurant?" is sent to the user's phone, and the operation proceeds only after approval arrives. It can be used together with MCP elicitation (a request for user confirmation).

- **The service writes the approval text.** The merchant, product, amount, and cancellation terms shown in the push are filled in by the service from its own data (CIBA `binding_message`). If the description sent by the agent were shown as is, the user could mistake a request from an agent that was deceived by instructions in an external document (prompt injection) for a legitimate request.
- **Re-approval request signal:** If the token is valid but re-approval is needed, the gateway returns an RFC 9470 step-up response (`401`, `error="insufficient_user_authentication"`). For agents that do not support CIBA, it passes the address of the service's approval screen using the URL mode of MCP elicitation.

### Permission revocation

Users must be able to revoke permissions at any time, both from the service's account screen ("Connected agents") and from the agent app. Revocation is handled by RFC 7009 token revocation. Access token lifetime is 15 minutes or less, and the refresh token is revoked immediately upon revocation, so that revocation takes effect no later than the moment the access token expires. A service that needs immediate effect sends a revocation event to the gateway using OpenID Shared Signals (CAEP).

## 08. Billing and payment

ACI divides the cases where money changes hands into three.

| Type | Who pays whom | Method |
|---|---|---|
| Per-call billing | Agent operator → service | The gateway records usage for each call according to the rate table in the manifest, and settles monthly. The service decides the prices, for example free lookups and a small fee per reservation. |
| Transaction payment | User → service | ACI standardizes "what was approved, and for how much", and the actual payment is handled by an adapter. AP2 intent and cart approval proofs, ACP payment tokens, card-issuer agent tokens and domestic payment gateways (PGs) all link to the same approval record. |
| Performance fee | Service → agent operator | A fee on reservations and orders the agent generated. It is settled on the basis of the transaction records in the receipts. The structure is the same as affiliate marketing. |

Paying for each individual API call immediately (such as a micropayment through an HTTP 402 response, as in x402) is left as an option. In Korea, monthly settlement between businesses is more realistic.

### Usage records and reconciliation

For monthly settlement to finish without disputes, both sides must record in the same format. For every `tools/call`, the gateway records the following fields.

| Field | Content |
|---|---|
| `id`, `ts` | Record ID, processing time |
| `agent`, `user` | Agent key directory origin, user identifier (pairwise) |
| `tool`, `scope` | The tool called and its permission scope |
| `unit`, `price_krw` | Billing unit and unit price |
| `status` | `ok`, `tool_error`, `upstream_error`, `denied` |

Only `ok` and `tool_error` (the agent's responsibility, such as invalid input) are billed. Service failures (`upstream_error`) and gateway denials (`denied`) are not billed. The service provides a monthly statement signed as a JWS, and the operator reconciles it against its own records. If the difference exceeds the ratio set in the terms, the operator disputes it record by record.

## 09. Audit: signed receipts

For every tool call that changes state (reservation, payment, cancellation), the gateway returns a receipt signed as a JWS. The agent and the service each keep the same receipt, so in a dispute both sides can prove who did what, based on which approval.

```bash
// protected header
{ "alg": "EdDSA", "kid": "gw-2026-12", "typ": "aci-receipt+jwt" }
// payload
{
  "rid": "rcpt_01JF6Q8Z3K",
  "iss": "https://api.example.co.kr",
  "iat": 1765181000,
  "user": "user-8f2c",
  "agent": "agent:planner@agent.example",
  "delegation": ["agent:planner@agent.example", "agent:booking@agent.example"],
  "tool": "reservation.create",
  "args_sha256": "9c1e5b0f...",
  "approval": { "type": "ciba", "ref": "auth_req_77d1" },
  "mandate_ref": "ap2:cart:7d1a...",
  "amount": { "currency": "KRW", "value": 30000 },
  "result": "confirmed",
  "idempotency_key": "7c0f3a52-1d2e-4c55-9f1e-5b8a2d7e0c11",
  "billing": { "unit": "tool_call", "price_krw": 50 },
  "prev": "u3H0n6rB0m3kq9d2JZbqf1pQm8l5c0J0qM0m3cPq7xA"
}
```

*Receipts contain a hash instead of the original request, which reduces exposure of personal information. `args_sha256` is computed after the arguments are canonicalized (RFC 8785 JCS).*

- **Public verification keys:** The gateway publishes its receipt-signing public keys at the manifest's `receipts.jwks_uri`. Even after a key is rotated, the old public key keeps being published for the retention period so that past receipts can still be verified.
- **Hash chain:** `prev` is the SHA-256 of the previous receipt's JWS. Because the gateway chains receipts in issue order, deleting a receipt or inserting one afterward breaks the chain and is exposed.
- **Denial records:** A state-changing operation blocked by a limit overrun or a refused re-approval also leaves a receipt with `result: "denied"`. The fact that "the agent tried but was blocked" is also evidence in a dispute.
- **Retention period:** Under the Act on the Consumer Protection in Electronic Commerce (전자상거래법), records of contracts and withdrawal of offers, and records of payment and supply of goods, must be kept for 5 years, and records of consumer complaints and dispute handling for 3 years. The default receipt retention period is 5 years (`retention_days: 1825`).

## 10. Reliability: idempotency, errors and outages

### Idempotency key

When the network drops, an agent sends the same request again. So that a payment is not made twice, requests for state-changing operations (`mutating` tools) must carry an `Idempotency-Key` header (IETF draft). If the same key arrives again, the gateway does not call the service again and returns the original result and receipt as they were. If the same key arrives with different arguments (`args_sha256` mismatch), the request is rejected. Keys are kept for 24 hours.

### Standard error responses

Authentication and authorization errors are reported with an HTTP status code and the `WWW-Authenticate` header, as in the MCP authorization specification. Tool execution errors are reported with `isError` in the MCP result. The body has the form `{"error": "<code>", "message": "…"}`.

| Situation | HTTP | ACI error code | Information returned |
|---|---|---|---|
| Signature missing, mismatched or expired; body digest mismatch | 401 | `aci_signature_invalid` | Detailed reason |
| Nonce reuse | 401 | `aci_signature_replay` |  |
| Unregistered agent | 403 | `aci_agent_not_allowed` | Registration guide URL |
| Token missing, expired or invalid | 401 | `aci_token_invalid` | `WWW-Authenticate: Bearer resource_metadata="…"` |
| Insufficient scope | 403 | `aci_insufficient_scope` | `error="insufficient_scope", scope="…"` |
| Re-approval required | 401 | `aci_step_up_required` | RFC 9470 `insufficient_user_authentication` |
| Amount or count limit exceeded | 403 | `aci_limit_exceeded` | Remaining limit |
| Request rate exceeded | 429 | `aci_rate_limited` | `Retry-After` |
| Idempotency key missing or conflicting | 400 / 422 | `aci_idempotency_error` |  |
| Unsupported ACI version | 400 | `aci_version_unsupported` | List of supported versions |
| Service failure or timeout | 502 / 504 | `aci_upstream_error` |  |

### Behavior during outages

The gateway does not let through a request it cannot verify (fail-closed). If it cannot fetch the key directory or the authorization server's public keys, it verifies with cached keys, and if there is no cache it rejects the request. When the service does not respond, state-changing operations are not retried automatically; the agent retries with the same idempotency key.

## 11. Example call flow

A user has asked an agent: "Book a table for two on Christmas Eve evening and pay the deposit."

```mermaid
sequenceDiagram
  actor U as User
  participant A as Agent
  participant G as AgentGW
  participant AS as Authorization server
  participant S as Service API
  A->>G: GET /.well-known/aci.json
  G-->>A: Manifest (MCP URL, scopes, pricing)
  A->>AS: OAuth 2.1 + PKCE (aci:read aci:reserve aci:purchase)
  AS->>U: Login and consent screen
  U-->>AS: Consent (deposit limit KRW 50,000, one time)
  AS-->>A: Access token (DPoP-bound)
  A->>G: MCP tools/call reservation.search (signature + token)
  G->>G: Verify agent signature, scope and limit
  G->>S: Internal API call
  S-->>G: Available times
  G-->>A: Result + usage record
  A->>G: tools/call reservation.create (deposit KRW 30,000, Idempotency-Key, body digest signed)
  G->>G: Verify signature, nonce, digest, scope and amount limit
  G->>AS: High-risk operation, CIBA re-approval request (approval text generated from service data)
  AS->>U: Push notification "Example Restaurant 12/24 19:00, 2 people, approve payment of KRW 30,000 deposit?"
  U-->>AS: Approve
  G->>S: Execute reservation and payment (payment adapter)
  S-->>G: Confirmed
  G-->>A: Result + signed receipt (linked to the previous receipt by prev)
```

## 12. Security threat model

These are the main threats ACI must stop, and the responses. Threats specific to agents, such as prompt injection, are cases where **a legitimate agent is deceived** into sending a bad request. Signatures and tokens alone cannot stop them, so limits and user re-approval must also be in place.

| Threat | Example | Response |
|---|---|---|
| Agent impersonation | Sending requests under another operator's name | Request signatures; allow only registered key directories |
| Request tampering | Swapping the payment amount in transit | Content-Digest signature, TLS |
| Replay | Resending a signed payment request | `created`, `expires`, `nonce`, idempotency key, `max_uses` |
| Token theft | Token leaked from logs or memory | Bind to the agent key with DPoP, lifetime of 15 minutes or less, immediate revocation |
| Privilege escalation during delegation | A sub-agent requests broader permissions than the original | Token exchange allows only the same or a narrower scope; `act` chain check |
| Prompt injection | An instruction inside a web page makes the agent attempt a large payment | RAR amount limit, re-approval with text generated by the service, denial receipts |
| SSRF | A malicious `Signature-Agent` address induces lookups into the gateway's internal network | HTTPS only, block private ranges, size and time limits, check the registered list first |
| Receipt forgery or deletion | One side erases an unfavorable record | JWS signature, hash chain, kept by both sides |
| Excessive calls | A malfunctioning agent runs out of control | Per-agent and per-user rate limits, operator-level blocking |

## 13. Conformance levels

So that service providers do not have to do everything at once, ACI is divided into four levels. Each level includes the levels below it.

#### ACI L1: Identification

The stage that moves from blocking to selective allowing.

- Agent signature verification (including body digest)
- Replay prevention
- Block unidentified traffic
- Publish the manifest

#### ACI L2: Lookup

Removes the reason to scrape screens.

- MCP lookup tools, tool-to-scope mapping
- OAuth 2.1, `aci:read`
- Standard error responses
- Rate limiting, per-call billing

#### ACI L3: Transactions

Opens up reservations and payments.

- RAR limits, DPoP
- CIBA re-approval
- Idempotency keys
- Payment adapter, signed receipts (hash chain)

#### ACI L4: Delegation and settlement

Extends to the ecosystem.

- Token-exchange delegation chain
- Settlement statements and reconciliation, performance fees
- Dispute and refund API
- Immediate effect of permission revocation

## 14. Benefits by stakeholder

| Party | Problem today | What ACI provides |
|---|---|---|
| Service provider | Scraping load, inability to tell bots from fraud, unclear responsibility, loss of customer touchpoints and ad revenue | Lower load through a structured channel, only identity-verified agents allowed, clear responsibility through receipts, per-call billing and a new sales channel, member accounts and brand preserved |
| Agent operator | Handling blocks and workarounds service by service, breakage whenever a screen changes | A stable official API, the same integration method as services grow, legitimate standing |
| User | Anxiety about handing an agent an ID and password, difficulty getting remedies for a wrong payment | Scope-limited tokens instead of passwords, direct approval before payment, permission revocation at any time, receipt-based refunds |
| Policy and oversight | No means of regulating new types of services | A foundation on which the same consent, authentication and audit framework as MyData can be applied as is |

## 15. Korean legal and regulatory considerations

The following are issues to examine during design, and legal review is needed before anything is finalized.

| Law | Issue | ACI design response |
|---|---|---|
| Electronic Commerce Act | Whether an order placed by an agent can be regarded as the user's intent to make an offer; offer withdrawal and confirmation procedures | User re-approval (CIBA) for every transaction, with the approved content recorded in the receipt. The service itself displays the product, amount and cancellation terms on the re-approval screen (offer confirmation) |
| Electronic Commerce Act (record retention) | Who bears the duty to retain contract and payment records (5 years) and dispute-handling records (3 years), and in what form | Signed receipts are used as retention records, with a default retention of 5 years. The service and the agent operator each keep their own copy |
| Electronic Financial Transactions Act (전자금융거래법) | The permitted scope for a third-party agent to use an access medium (password, token), and allocation of liability for incidents | No password sharing; use only tokens that are limited in scope and amount and bound to a key; payment is processed through PG and card-issuer tokens |
| Personal Information Protection Act (개인정보보호법) | Whether a service passing member information to an agent operator is third-party provision, and the relationship with the right to request data transmission | Per-item consent for `aci:profile`, minimal collection, hashes instead of originals in receipts, pairwise user identifiers per operator |
| Personal Information Protection Act (cross-border transfer) | If the agent operator is a foreign business or processes data abroad, providing member information may fall under the cross-border transfer rules | Collect the processing country at operator registration, and show the recipient and the country on the `aci:profile` consent screen |
| Identity verification | Industries that require identity verification (medical reservations, financial products, etc.) | The authorization server raises the level through identity authentication (step-up authentication), and the agent receives only the result |

## 16. Reference implementation: AgentGW

MCP spread quickly because ready-to-use SDKs came with the specification. Along with the specification documents, the following are released as open source under the MIT license as **AgentGW** ([github.com/r2d209git/AgentGW](https://github.com/r2d209git/AgentGW)). ACI is the interface; AgentGW is the running gateway that implements it.

| Component | Role |
|---|---|
| AgentGW | A proxy placed in front of an existing API or MCP server. It handles agent signature verification, token, scope and limit checks, rate limiting, usage recording, re-approval integration and receipt signing. The service only needs to keep its business logic. |
| Service SDK | Manifest generation, an adapter that wraps an existing REST API as MCP tools, and the payment adapter interface |
| Agent SDK | Reading manifests, signing requests, OAuth and token exchange, receipt verification and storage |
| Conformance tests | Automated checking tools for each level. Services and agents that pass receive an ACI level badge |

### Gateway structure

The gateway sits in the path of every agent request, so it must be easy to attach and must not slow things down. It is therefore split into two parts.

```bash
Agent ──HTTPS──▶ ┌──────────── AgentGW ────────────────┐ ──▶ Existing service
                 │ Interface (Python · FastAPI)             │     (REST API or
                 │  Publish manifest/metadata, MCP handling,│      MCP server)
                 │  config/policy, upstream calls, usage log│
                 │        │ function call (PyO3)            │
                 │ Core engine (Rust · agentgw_core)            │
                 │  Signature base construction, Ed25519    │
                 │  verification, JWS signing/verification, │
                 │  JWK thumbprint, body digest, canonical  │
                 │  hash, rate limiting, nonce cache        │
                 └──────────────────────────────────────────┘
```

- **Interface (FastAPI):** The part that differs for each service. A single configuration file defines the tools, scopes, pricing and upstream service address.
- **Core engine (Rust):** The cryptographic operations and state management that every request must pass through. It is packaged as a Python extension module and called without a network round trip, and it releases the Python interpreter lock (GIL) during computation to secure concurrent throughput. The same engine is also used in the agent SDK.
- **Two ways to connect to the upstream service:** If an MCP server already exists, the gateway inspects requests in front of it and passes them on (pass-through mode). If there is only a REST API, the gateway acts as the MCP server using the tool-to-API mapping in the configuration (translation mode). The upstream service receives only the verified identity (`X-ACI-User`, `X-ACI-Agent`, `X-ACI-Scopes`) instead of the user's token or the agent's signature.
- **Performance target:** When key and token caches hit, the latency the gateway adds is p99 10 ms or less.
- **Operations tooling:** Metrics and event collection and the configuration manager (validate, apply, history, audit, rollback) are built into the gateway. If a UI is needed, install the admin console plugin separately and attach it on a separate port ([Installation guide](#18-installation-guide)).
- **Scaling to multiple instances:** Move rate limits, nonces, idempotency keys and limit usage records to a shared store such as Redis. The receipt hash chain is kept separately per instance.

## 17. Software stack and processing flow

These diagrams show the parts that make up the reference implementation and the path a single request takes. The goal is for service operators, agent operators, and security staff to discuss the same picture.

### Overview of the components

![ACI software stack and deployment](images/en-figure-1.svg)

*Figure 1. The default install is a single gateway. The admin console is a plugin that you install and attach only when needed.*

| Component | Install | Language | What it does |
|---|---|---|---|
| agentgw | Required | Python 3.12 · FastAPI | • Request handling: public listener, request pipeline, policy and transactions, upstream service connection<br>• Records: usage, receipts<br>• Operations: config manager, metrics and event collection, plugin spec |
| agentgw_core | Required (bundled with the gateway) | Rust (PyO3 extension) | • Verification: request signatures, tokens, DPoP, directory response signatures<br>• Computation: body digest, JSON canonicalization<br>• Control: rate limiting, nonce cache<br>• The agent SDK uses the same engine. |
| State store | Required (one of two) | Memory or Redis | Holds rate limits, nonces, idempotency keys, and amount limit usage. Memory is for a single process only; use Redis when you scale out to several instances. |
| Record DB | Required (created automatically) | SQLite | Holds usage records, the receipt hash chain, config change audit, and alert events. |
| agentgw-admin | Optional | Python + React | The admin console. It provides monitoring screens, config viewing, adding, editing and rollback, and Prometheus `/metrics`, and it is opened only on a separate port. |

### The path of a single request

![Processing steps for a single request](images/en-figure-2.svg)

*Figure 2. If a request is rejected at an early step, later steps do not run. The service receives only requests that passed through step 10.*

- **Cheap, fast checks come first:** Checks that need little computation, such as address, signature, and rate, are placed at the front. Forged and excessive requests are therefore filtered out before the token is verified.
- **Only mutating operations go through the transaction steps:** Tools such as booking, payment, and cancellation must pass the idempotency key, amount limit, and re-approval in turn, and every outcome leaves a signed receipt. Even when a request is blocked, a "denial" receipt is recorded.
- **When the outcome is unclear, the request is not run again:** A failure where it cannot be known whether the service received the request (timeout, dropped connection, 5xx) is treated as possibly executed. In that case the limit is not returned, and a retry with the same idempotency key does not run the operation again. This prevents double payment.
- **Config changes follow the same principle:** A setting changed in the admin console takes effect only after it passes validation, and requests already in progress finish with the settings that applied before the change. Every change is kept in history and audit records and can be rolled back.

## 18. Installation guide

This guide is for **service operators** who want to put an AgentGW in front of an existing service. Installing the gateway alone enables every ACI feature (L1 to L3). Add the admin console when you want it.

- **What you need:** A Linux server, Python 3.12, a Rust toolchain (when building from source), a public HTTPS address, and a load balancer or reverse proxy in front to terminate TLS
- **Decide in advance:** The tools and scopes to expose, the upstream service address (REST or MCP), the authorization server that issues tokens, and the agent operators to allow
- **For multi-instance operation:** You need one Redis (single node or Sentinel). Redis Cluster is not supported yet.

### Basic install: gateway only

1. **Install.** From the repository root, build the Rust core engine and then install the gateway.

   ```bash
   python3.12 -m venv .venv
   .venv/bin/pip install maturin
   (cd core/agentgw-core-py && VIRTUAL_ENV=$PWD/../../.venv ../../.venv/bin/maturin develop --release)
   .venv/bin/pip install -e gateway            # When using Redis: -e 'gateway[redis]'
   ```
2. **Create the receipt signing key.** This is the Ed25519 private key that signs the receipts the gateway issues. The public key is published automatically at `/.well-known/aci-receipt-keys.json`.

   ```bash
   mkdir -p keys
   .venv/bin/python -c "import agentgw_core; print(agentgw_core.generate_ed25519_jwk())" > keys/receipt.jwk.json
   chmod 600 keys/receipt.jwk.json
   ```
3. **Write `gateway.yaml`.** Below is a minimal configuration that exposes one REST API as two tools. All options are in `examples/restaurant/gateway.yaml` and `gateway/README.md`.

   ```yaml
   public_base_url: "https://aci.myshop.example"   # Public address agents connect to
   service: { name: "My Shop", operator: "myshop.example" }
   upstream: { type: rest, base_url: "http://10.0.0.12:8080", timeout_s: 10 }
   authorization:
     issuer: "https://login.myshop.example"
     jwks_uri: "https://login.myshop.example/jwks.json"
     scopes:
       "aci:read":     { risk: low }
       "aci:purchase": { risk: high, consent: per-transaction }
   agents:
     registered_only: true
     allowed_directories:
       - "https://agent.example/.well-known/http-message-signatures-directory"
   metering:  { db_path: "var/agentgw.db", price_krw: { "aci:read": 0, "aci:purchase": 50 } }
   receipts:  { signing_key_file: "keys/receipt.jwk.json" }
   state:     { backend: memory }                  # Multiple instances: { backend: redis, redis_url: "redis://..." }
   tools:
     product.search:
       scope: "aci:read"
       input_schema: { type: object, properties: { q: { type: string } }, required: [q] }
       rest: { method: GET, path: "/products" }
     order.create:
       scope: "aci:purchase"
       mutating: true                              # Idempotency key, limit, and receipt apply
       amount: { value: "/total", currency_const: "KRW" }
       input_schema:
         type: object
         properties: { product_id: { type: string }, total: { type: integer, minimum: 0 } }
         required: [product_id, total]
       rest: { method: POST, path: "/orders" }
   ```
4. **Run it.** The gateway accepts requests on an internal port, and the proxy in front receives public HTTPS and forwards it.

   ```bash
   .venv/bin/python -m agentgw --config gateway.yaml --host 127.0.0.1 --port 8000
   ```
5. **Check that it works.** When all three addresses below respond, you are ready to connect agents.

   ```bash
   curl -s https://aci.myshop.example/healthz
   curl -s https://aci.myshop.example/.well-known/aci.json            # Manifest: tools, scopes, prices
   curl -s https://aci.myshop.example/.well-known/oauth-protected-resource/mcp
   ```

### Pre-production checklist

| Item | Recommended setting | Reason |
|---|---|---|
| Development options | Delete the `dev:` block | Allowing http directories and private IPs is for demos only. |
| Upstream service access | Allow only requests coming from the gateway IP | Calls that bypass the gateway skip signature and limit checks. |
| Number of processes | 1 with the memory store; switch to Redis to scale out | If you start several processes with the memory store, the gateway refuses to start. |
| Tokens for mutating operations | `require_dpop: true` | Even if a token leaks, it cannot be used without the agent key. |
| Directory response signing | `directory.require_signed_response: true` (default) | Prevents keys the operator does not hold from being slipped into the directory. |
| Off-box audit retention | Keep the `agentgw_config_audit_head` metric and `config_change` events in Prometheus or a log system | If someone with DB write access edits the audit records or deletes the tail, it can be detected only by comparing against the last record position kept outside. |
| Backup | `var/agentgw.db` and the `config_history` directory | The receipt chain and config audit records are material for disputes and audits (kept 5 years by default). |

### Optional install: admin console plugin

The gateway works the same without the console.

- If you install the plugin but do not list it in the config, it is not loaded.
- If you list it in the config but have not installed it, the gateway prints how to install it and stops starting.

1. **Install the plugin.** The UI is bundled in the package already built, so Node.js is not needed.

   ```bash
   .venv/bin/pip install -e plugins/agentgw-admin      # Release: pip install 'agentgw[admin]'
   ```
2. **Create an access token.** The token is printed only once, and only its hash goes into the config. Create `viewer` for people who only view, and `editor` for people who change settings.

   ```bash
   .venv/bin/python -m agentgw_admin token --name platform --role editor
   ```
3. **Add the plugin to the config and restart the gateway.**

   ```yaml
   plugins:
     admin:
       bind: "127.0.0.1:9101"                       # Separate from the public port. tls is required for an external address
       tokens:
         - { name: "platform", role: editor, sha256: "<output of step 2>" }
   config_history: { dir: "var/config-history", keep: 50 }
   ```
4. **Connect.**

      - Open `http://127.0.0.1:9101/admin/` in a browser and enter the token.
      - To view it remotely, use an SSH tunnel or an internal-network TLS address.
      - Prometheus scrapes `/metrics` on the same port with a viewer token.

### Try it all at once

The Example Restaurant demo starts a fake service, an agent key directory, and an authorization server, then runs 15 steps automatically.

- Normal flow: discovery, token issuance, lookup, payment re-approval, receipt issuance, retry with the same key
- Rejection flow: limit exceeded, user denial, use of a stolen token, unsigned directory, and more

```bash
bash examples/restaurant/run_demo.sh            # Gateway only
bash examples/restaurant/run_demo.sh --admin    # Also starts and keeps the console (:9101); token in var/admin-tokens.txt
```

## 19. Integration guide

Four parties connect through ACI. This section lists what each one prepares and what each one receives.

| Party | What to prepare | What it receives |
|---|---|---|
| Service (upstream API) | Tool-to-API mapping, idempotency key handling, blocking access that bypasses the gateway | Verified identity headers, signed receipts, usage records |
| Agent operator | Signing key, signed key directory, authorization server registration | Manifest, tool call results, receipts |
| Authorization server | Issuing JWT access tokens (DPoP, RAR), CIBA re-approval | Re-approval requests from the gateway |
| Operations and monitoring | Prometheus, alert channel | Metrics, events, configuration audit records |

### A. Connecting a service (service operator)

**Choose a connection mode.**

- **Translation mode** (`upstream.type: rest`): Use this when you only have a REST API. The gateway acts as the MCP server on your behalf.
- **Pass-through mode** (`upstream.type: mcp`): Use this when you already have an MCP server. The gateway only inspects requests at the front and then forwards them.

| Translation mode setting | Meaning |
|---|---|
| `rest: { method, path }` | The API that the tool calls. You can put arguments in the path, such as `{reservation_id}`. The remaining arguments go in the query string for GET and in a JSON body for other methods. |
| `input_schema` | The argument format. Fields that are not defined are rejected (including those in nested objects). |
| `mutating: true` | The tool changes state. Idempotency keys, amount limits, re-approval, and receipts apply. |
| `amount` | The argument location (JSON Pointer) that holds the payment amount, and its currency. The gateway compares this value with the amount limit in the token. |
| `approval_message` | A template for the text shown on the user's phone during re-approval. The gateway builds the text from verified arguments and does not use any description sent by the agent. |

**The request a service receives** contains neither the user token nor the agent signature. Only the results the gateway has verified are passed along as headers.

| Header | Content | What the service does |
|---|---|---|
| `X-ACI-User` | The user identifier (sub) from the token | Link to the member account |
| `X-ACI-Agent` | The agent's key directory address | Per-operator statistics and policy |
| `X-ACI-Scopes` | The scopes used for this call | Additional permission checks (optional) |
| `X-ACI-Request-Id` | The gateway request number | Log reconciliation |
| `Idempotency-Key` | The idempotency key for a mutating operation (hashed per agent and user) | **Process the same key only once.** The gateway also prevents duplicates, but when the outcome is unknown this is the last line of defense. |

**The meaning of response status codes** is also defined.

- **400, 404, 409, 422:** Treated as "the request was rejected and nothing changed." They are handled as billable tool errors.
- **5xx and timeouts:** Treated as "it may have been executed." So when a service returns a failure as 5xx, it should also provide a lookup API that can confirm whether anything actually changed.

### B. Connecting an agent (agent operator)

1. **Create a signing key and publish the key directory.**

      - Publish the public key of an Ed25519 key as a JWKS at `/.well-known/http-message-signatures-directory` on the operator's domain.
      - Attach a **directory signature to every response**. Use one signature per key, an expiry time is required, and the validity period is at most 24 hours.

   ```bash
   sig_input, sig = agentgw_core.sign_directory_response(
       "agent.example", private_jwks_json, created=now, expires=now + 3600)
   # Response headers: Content-Type: application/http-message-signatures-directory+json
   #           Signature-Input: sig_input   Signature: sig
   ```
2. **Register with the service.** At the `agent_registration` address in the service manifest, register the operator information and the directory address. The service adds this address to `allowed_directories`.
3. **Read the manifest and obtain a token.**

      - Check the tools, scopes, and pricing at `/.well-known/aci.json`.
      - Get user consent from the authorization server using OAuth 2.1 + PKCE.
      - For mutating operations, get a token bound to the agent key with DPoP, together with an amount limit (`authorization_details`).
4. **Sign every request.** Attach the following headers to the MCP request (`POST /mcp`).

   ```yaml
   Signature-Agent: "https://agent.example/.well-known/http-message-signatures-directory"
   Content-Digest:  sha-256=:...:
   Authorization:   DPoP eyJ...            DPoP: eyJ...   (mutating operations)
   Idempotency-Key: "booking-7f3a"         (mutating operations, same value on retry)
   Signature-Input: sig1=("@method" "@authority" "@path" "content-digest" "authorization" "dpop"
                    "signature-agent");created=...;expires=...;nonce="...";keyid="<JWK thumbprint>";tag="web-bot-auth"
   Signature:       sig1=:...:
   ```
5. **Keep the receipts.** Verify the receipt (JWS) in a mutating operation's response with the public key at `/.well-known/aci-receipt-keys.json`. Then show it to the user or keep it in case of a dispute.

**Error handling table:** The agent decides whether to retry according to the rules below.

| Response | Meaning | What the agent does |
|---|---|---|
| 401 `aci_signature_invalid` / `aci_signature_replay` | Signature or directory problem / nonce reused | Check the signature construction, the clock, and the directory signature, then sign again with a new nonce |
| 401 `aci_token_invalid` | Token expired, audience mismatch, or DPoP error | Refresh the token and generate a new DPoP proof |
| 401 `aci_step_up_required` | Re-approval timed out | Tell the user and try again later |
| 403 `aci_insufficient_scope` | Scope is insufficient | Get user consent again with the required scope |
| 403 `aci_limit_exceeded` / `aci_step_up_denied` | Amount limit exceeded / the user declined | **Do not retry.** Report the result to the user (including the denial receipt). |
| 409 / 422 `aci_idempotency_error` | The same key is still being processed / the same key was used with different content | For 409, retry with the same key after a short wait. For 422, the content has changed and this is a new request, so use a new key |
| 429 `aci_rate_limited` | Request rate limit or re-approval request limit exceeded | Wait for the `Retry-After` period, then retry |
| 502 / 504 `aci_upstream_outcome_unknown` | It is unknown whether the service executed the request | Retry **only with the same key** (the same result is returned). Sending it again with a new key risks double execution. |
| 503 `aci_unavailable` | The gateway state store has failed | Retry with the same key after a short wait |

### C. Connecting an authorization server

- **Access token:** Use an RFC 9068 JWT (`typ: at+jwt`).

      - Set `aud` to the gateway's MCP address, and also include `scope`, `sub`, `exp`, and `jti`.
      - Add `cnf.jkt` (the thumbprint of the agent's DPoP key) to tokens for mutating operations.
- **Amount limit:** Put it in `authorization_details` in the form `{"type": "aci_purchase", "max_amount": {"currency": "KRW", "value": 50000}, "max_uses": 1, "valid_until": ...}`. Usage is counted per delegation (grant), so reissuing a token does not reset the limit.
- **Re-approval (CIBA):** The gateway sends `login_hint` (the user) and `binding_message` (text built by the service) to the backchannel authentication endpoint and polls for the result. To prevent notification floods, the following limits apply.

      - At most 1 pending request per user
      - At most 5 requests per minute
      - After 3 denials in a row, no requests are sent for 10 minutes
- **Verification keys:** Put the location of the token-signing public keys in the gateway setting `authorization.jwks_uri` (or a file).

### D. Connecting operations and monitoring

- **Metrics:** Prometheus scrapes one of two addresses. The main metrics are as follows.

      - If you use the console plugin, `/metrics` on that port
      - If you do not use the plugin, a dedicated port opened with `observability.metrics_bind`

      - Request count and latency: `agentgw_requests_total`, `agentgw_request_duration_seconds`
      - Denial reasons: `agentgw_denials_total`
      - Unknown outcome: `agentgw_upstream_requests_total{outcome="unknown"}`
      - Alarms: `agentgw_alarms_total`
- **What to set alerts on:**

      - A rise in unknown outcomes: this may be a service outage, and you need to reconcile whether the requests were actually processed.
      - Receipt issuance failures
      - State store errors
      - A spike in directory signature failures
- **Audit:**

      - You can verify the receipt chain on the console's receipts screen.
      - The change history screen shows who changed what and when, and lets you roll back to an earlier version.
      - User identifiers appear only as hashes on screens and in events.

## 20. Roadmap and governance

The schedule below is a proposal.

- **2027 Q1**: Publish spec v0.2, gateway prototype (L1, L2 + signed receipts), first release of the agent SDK
- **2027 Q2**: Pilot in the reservation sector: 2-3 agent operators and 3-5 service providers. Start with areas where payment risk is low and the conflict over blocking is large
- **2027 Q3**: Spec v0.5, L3 (transactions and payments) pilot, domestic PG adapter
- **2027 Q4**: Spec v1.0, expansion to the shopping sector, propose a TTA group standard, propose it to the Agentic AI Foundation as an MCP extension

### Governance

- At first, the spec and the reference implementation are managed together in a public repository.
- A working group is formed with agent operators and service providers participating in equal numbers. If only one side is present, adoption stalls.
- Once stable, the work moves to a domestic standard (TTA) and an international standard (the MCP ecosystem) respectively.

## 21. Open issues

| Issue | Details | Direction |
|---|---|---|
| Competing payment standards | It is unclear which of AP2, ACP, and the card network protocols will survive | An adapter structure avoids tying ACI to any one protocol, and only the approval record is standardized |
| Incentives to participate | Service providers have little reason to open up early on | Show the fraud and load reduction from L1 alone, and offer a performance-fee model |
| Customer touchpoint | Concern that services will become subcontractors of agents | Keep member accounts, let the service decide the data scope, and provide a brand display field |
| Key theft | If an agent key or token is stolen, abuse could be large-scale | Short token lifetime, DPoP binding, key revocation list, automatic re-approval on anomalous transactions |
| Legal uncertainty | The legal effect of agent orders and the allocation of liability | Settle the interpretation with regulators during the pilot, and use a regulatory sandbox if needed |
| Agent trust framework | If each service vets operators separately, the cost is high and it becomes a barrier to entry | Review a shared registry and revocation list run by the working group (v0.5) |
| Changes in draft standards | Web Bot Auth, Client ID Metadata Document, idempotency keys, and RateLimit headers are still drafts and may change | Pin the draft version adopted in each ACI version and reflect it in conformance tests |
| Multi-instance state | When several gateways run, limit, nonce, and idempotency state diverge | Standardize the shared store interface and include a Redis adapter in the reference implementation |

## 22. Referenced standards

| Standard | How ACI uses it | Maturity |
|---|---|---|
| MCP | Connection layer (tool calls, authorization spec, elicitation) | De facto standard |
| OAuth 2.1 | User authorization | Widely used |
| RFC 9728 / 8414 / 8707 | Resource and authorization server metadata, token audience designation | RFC |
| Client ID Metadata Document | OAuth clients without prior registration (adopted in the MCP authorization spec) | Draft |
| RFC 9421 HTTP Message Signatures | Signing agent requests | RFC |
| Web Bot Auth | Agent key directory, signing conventions | IETF draft |
| RFC 9396 RAR | Limits on amount, count, and period | RFC |
| RFC 8693 Token Exchange | Delegation chains and scope narrowing | RFC |
| RFC 9449 DPoP | Binding tokens to the agent key | RFC |
| OpenID CIBA | Re-approval for high-risk operations | Final spec |
| AP2 (Google) | Proof of purchase intent and cart approval | Competing |
| ACP (OpenAI, Stripe) | Agent payment flow, payment tokens | Competing |
| Visa Intelligent Commerce, Mastercard Agent Pay | Card network agent tokens | Competing |
| x402 (Coinbase) | Per-call micropayments (optional) | Early |
| A2A | Agent-to-agent communication (optional) | Spreading |
| RFC 9530 Digest Fields | Request body digest (Content-Digest) | RFC |
| RFC 9068 JWT Access Token | Access token format that the gateway verifies | RFC |
| RFC 9470 Step-Up Authentication | Signal that re-approval is needed | RFC |
| RFC 7009 Token Revocation | Revoking permissions | RFC |
| RFC 7638 / 6901 / 8785 | JWK thumbprint (keyid), JSON Pointer (amount path), JSON canonicalization (argument hash) | RFC |
| Idempotency-Key header | Preventing duplicate execution of mutating operations | IETF draft |
| RateLimit headers | Advertising request rate limits | IETF draft |
| OpenID Shared Signals (CAEP) | Immediate propagation of permission revocation (optional) | Spreading |

## 23. Change log

| Version | Date | Changes |
|---|---|---|
| 0.4 | 2026-12-15 | The reference implementation is named **AgentGW** (Agent Gateway): ACI stays the interface specification, AgentGW is the working gateway source that implements it. Implementation identifiers were renamed (packages `agentgw`, `agentgw_admin`, `agentgw_core`, metrics `agentgw_*`); protocol identifiers (`aci:*` scopes, `/.well-known/aci.json`, `aci_*` error codes, `ACI-Version`) are unchanged. Released under the MIT license. |
| 0.3 | 2026-12-14 | • New: software stack and processing flow (component diagram and request processing step diagram), installation guide, integration guide (service, agent operator, authorization server, monitoring)<br>• Authentication: signed key directory responses (one signature per key listed in the directory, expiry time required, cache valid until the signature expires)<br>• Reliability: failures with unknown outcome (timeout, dropped connection, 5xx) keep the limit in place and are not re-executed with the same idempotency key, and the idempotency key is passed to the service as well<br>• Authorization: amount limit usage is counted per delegation (grant) rather than per token, and re-approval notification floods are prevented<br>• Reference implementation: observability (metrics, events), configuration manager (validate, apply, history, audit, roll back), optionally installed admin console plugin |
| 0.2 | 2026-12-08 | • Manifest: added `tools` (tool-to-scope mapping, amount path), `identity.signature`, `agent_registration`, `receipts` (verification keys, retention period), and the `ACI-Version` header<br>• Authentication: body digest and user token header signing required, target service pinning, validity period and nonce replay prevention, keyid as JWK thumbprint, agent registration and key directory lookup rules (SSRF prevention), key rotation, pairwise user identifiers<br>• Authorization: defined consent method values, gateway enforcement of limits, re-approval text generated by the service, RFC 9470 step-up, permission revocation<br>• Billing: usage record fields and billable items, monthly statement reconciliation<br>• Audit: receipt `iss`, `kid`, `prev` (hash chain), and idempotency key, publishing verification keys, denial records, retention period<br>• New: reliability (idempotency keys, standard error codes, behavior during failures), security threat model, change log<br>• Expanded conformance levels, domestic laws and regulations (record retention, cross-border transfer), reference implementation (gateway structure: FastAPI + Rust), open issues, and referenced standards |
| 0.1 | 2026-12-08 | First draft |

---

*AgentGW / Agent Connect Interface Technical Proposal v0.4 draft · 2026-12-15 · MIT License · The status of external standards is as of mid-2026 and should be rechecked before finalization.*
