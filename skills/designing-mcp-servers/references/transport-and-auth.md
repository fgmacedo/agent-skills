# Transport, state, primitives and authorization

Spec references point to revision 2026-07-28. Check `spec-baseline.md` and your
SDK before relying on anything introduced in that revision.

## Transport

| Deployment | Transport | Credentials | Logs |
|---|---|---|---|
| Local, single user, launched by the client | stdio | OS secret store; an env var only if passed to this one server, never exported globally | stderr (stdout is the protocol) |
| Remote, multi-user | Streamable HTTP, one endpoint (commonly `/mcp`) | OAuth 2.1 bearer token | Structured, to your log pipeline |
| Legacy HTTP+SSE | Do not build new ones | | |

Streamable HTTP rules
([spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http)):

- Validate `Origin`, 403 on mismatch (DNS rebinding).
- Local HTTP servers bind to 127.0.0.1 and still require a token; prefer stdio or
  a Unix socket.
- A closed response stream means the request is cancelled: stop the work.
- Disable proxy buffering on streamed responses (`X-Accel-Buffering: no`).
- Behind an identity-aware proxy or SSO wall, exempt the MCP path from browser
  redirects: an MCP client needs a 401 with `WWW-Authenticate`, not an HTML login
  page.

## State

- Design stateless, horizontally scalable servers. The 2026-07-28 revision removed
  the `initialize` handshake and `Mcp-Session-Id`; version and capabilities travel
  in each request's `_meta`.
- Cross-call state uses explicit handles: opaque, high-entropy, keyed as
  `user_id:handle` with the user from the verified token, lifetime stated in the
  description, actionable error on expiry. A handle is never authentication.
- `tools/list` must not vary per connection. It may vary by the caller's
  authorization (filter by scope).
- Return deterministic ordering and set `ttlMs`/`cacheScope` on list and read
  results where the SDK supports them.

## Primitives

| Primitive | Controlled by | Use for | Caveat |
|---|---|---|---|
| Tools | Model | Everything the agent must be able to do | The only primitive every client supports well |
| Resources | Application | Context the host attaches (files, records) | Uneven client support; do not put critical capability only here |
| Prompts | User | Slash-command style templates | Many gateways do not forward them |
| Elicitation | Server asks user | Missing input, confirmation of irreversible actions | Form mode must not ask for secrets or payment data; URL mode must not carry personal data or pre-authenticated links, and the server must verify the user who opens the URL is the one who triggered it |
| Tasks (extension) | Server | Long-running work: return a handle, client polls | Extension `io.modelcontextprotocol/tasks`; check SDK runtime support |
| Sampling, Roots, Logging | | Do not adopt in new servers | Deprecated in 2026-07-28 (12-month window) |

## Authorization for remote servers

Spec: [authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization),
[security best practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices).

The server is an OAuth 2.1 **resource server**:

1. Publish Protected Resource Metadata (RFC 9728).
2. Unauthenticated or invalid token: 401 with
   `WWW-Authenticate: Bearer resource_metadata="...", scope="..."`. Never a
   redirect.
3. Validate the audience: the token was issued for your canonical URI (RFC 8707).
   A token for another audience is rejected, even from a trusted issuer.
4. Insufficient scope: 403 `insufficient_scope` naming every required scope in one
   challenge.
5. Fail closed when configuration is missing (expected audience unset means 503,
   not "accept everything").
6. Re-derive identity on every request. Caching identity in a process global or
   context variable that outlives the request has caused cross-user leaks in
   practice.
7. Never log tokens.

### No token passthrough

```text
client --token(aud=mcp-server)--> MCP server --credential(aud=upstream)--> upstream API
                                     |
                       token exchange, or an internal credential
                       scoped to the same tenant and user
```

Forwarding the client's token upstream breaks audience checks, audit, rate limits
and the trust boundary (confused deputy). The exception that keeps the property is
an intermediary designed for it, where the upstream validates that the token's
audience is the intermediary and treats the verified identity as the trust anchor;
document that explicitly.

### Telling agent calls from human calls

An agent and a human sharing one credential look identical to upstream policy.
Mark every downstream call the server makes as agent-initiated, before the agent
runs (clients with static config cannot inject it later)
([AWS](https://aws.amazon.com/blogs/security/secure-ai-agent-access-patterns-to-aws-resources-using-model-context-protocol/)):

- session tags or a distinct client id on the upstream credential;
- a dedicated MCP scope that grants agent access without granting the full API
  (Salesforce `mcp_api`), so admins grant and audit it separately;
- per-invocation down-scoped credentials where the platform supports them.

Assume every permission you grant will be used; size it to the acceptable blast
radius.

### Custom agents and bots

A bot (Slack, Teams) built on a model API acts for the human who asked. Carry
that user's identity to the server (token exchange from the chat platform's
verified user to a user-bound token), never a shared bot credential with the
union of everyone's permissions. Unattended automation gets its own service
identity with the narrowest scopes, distinct from any human's.

### Internal servers behind a company gateway

Where one organization owns hosts, gateway and servers, the gateway can validate
SSO identity once and forward it, instead of each server running its own OAuth
flow (Pinterest, Uber). Each server still validates identity (signature, audience
or the gateway's assertion) and authorizes per tool. Third-party servers that
need the user's own credential are a documented exception, with token exchange at
the third party. See `platform-governance.md`.

### Proxying a third-party OAuth provider

If your server uses a static client id at a third-party provider on behalf of many
MCP clients: show your own consent screen per client before redirecting upstream,
match `redirect_uri` exactly, use single-use `state` set after consent, consent
cookies `__Host-` + Secure + HttpOnly + SameSite=Lax, block framing. Hold upstream
tokens server-side, encrypted, and give the client your own token
([Cloudflare](https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/)).

### Host-specific auth signals

Claude starts sign-in only on a transport-level 401 with `WWW-Authenticate`;
ChatGPT uses an `isError` tool result with `_meta["mcp/www_authenticate"]`. Emit
what each target host expects; details in `host-compatibility.md`.

### Scopes

- Scopes per tool, not per server.
- `scopes_supported` lists a minimal baseline; step up on demand.
- Access tokens of 1 hour or less; refresh tokens rotated on use. Clients without a
  challenge fall back to requesting every advertised scope, so keep the list small.
- No wildcard or omnibus scopes; no `offline_access` in challenges.
- Enforce authorization on the server per call; a scope claim is necessary, not
  sufficient.

### Client registration

Prefer Client ID Metadata Documents (CIMD). Dynamic Client Registration is
deprecated in 2026-07-28. An authorization server that fetches CIMD URLs must guard
against SSRF. Emit and validate `iss` (RFC 9207).

### B2B, headless clients and API keys

- Headless clients: prefer the `io.modelcontextprotocol/oauth-client-credentials`
  extension with JWT bearer assertions (RFC 7523) over client secrets; validate
  via JWKS and check scopes per request. Neither Claude nor ChatGPT supports
  `client_credentials`, so this is for custom agents.
- Enterprise customers: `io.modelcontextprotocol/enterprise-managed-authorization`
  (ID-JAG, cross-app access) lets the customer's IdP grant access centrally.
- Static API keys: never in a query string; treat the key as the organization's
  credential, not a user's identity; scope and bind it to a tenant like a token.
  The direction of travel is away from them: Stripe stops accepting full-access
  keys for MCP in December 2026 and answers with an OAuth challenge.
- Put quota, entitlement and metering at an edge or gateway so the server code is
  the same for internal and external use.
- Admins need switches per environment (live vs sandbox) and session revocation per
  user.

### Tenancy

- Every call is scoped by the tenant in the verified identity, enforced at the
  storage layer, not only in query code.
- Effective permission = token scopes intersected with the user's own
  record- and field-level permissions; if the public API does not enforce user
  permissions, the MCP layer must (HubSpot added a gateway for this).
- Another tenant's resource returns the same error as a missing one (no
  enumeration).
- Cross-tenant tests in CI.
