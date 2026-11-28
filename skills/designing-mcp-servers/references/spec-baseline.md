# Spec baseline

Written against revision **2026-07-28** (previous: 2025-11-25, 2025-06-18,
2025-03-26, 2024-11-05). Before relying on a feature below, confirm it in the
[changelog](https://modelcontextprotocol.io/specification/latest/changelog) and in
your SDK: SDK support for new features lags the spec.

## Changed in 2026-07-28

| Area | Change | Design consequence |
|---|---|---|
| Sessions | Stateless core: no `initialize` handshake, no `Mcp-Session-Id`; version and capabilities in each request's `_meta` | Any state is an explicit handle bound to the user |
| Discovery | `server/discover` is mandatory | Implement it; answer legacy GET/DELETE with 405 |
| Server-to-client requests | Multi round-trip requests: elicitation (and the deprecated sampling/roots) return `InputRequiredResult`; client retries with `inputResponses` and an opaque `requestState` | Confirmation flows are request/retry, not a held stream |
| Long-running work | Tasks moved to the extension `io.modelcontextprotocol/tasks` (`tasks/get`, `tasks/update`, `tasks/cancel`) | Return a task handle; check SDK runtime support |
| Extensions | Negotiated through an `extensions` capability | Optional features are explicit |
| Streams | SSE resumability removed; a broken stream means the client re-issues | Make tools idempotent where possible |
| Headers | `Mcp-Method`, `Mcp-Name` required; `x-mcp-header` can mirror a parameter | Validate headers against the body (-32020); never mirror secrets |
| Caching | `ttlMs`, `cacheScope` on results; deterministic tool order | Stable lists, cheaper polling, better prompt-cache hits |
| Schemas | Any JSON Schema 2020-12 keyword | Test what each client honours |
| Tracing | OTel trace context in `_meta` | Continue traces from the client |
| Results | Every result carries a required `resultType` | Check your SDK sets it |
| Errors | Resource-not-found moved from -32002 to -32602 | Update error mapping |
| Logging | Level set per request (`io.modelcontextprotocol/logLevel`); no `notifications/message` unless the request set it | Do not push logs unasked |

## Deprecated in 2026-07-28 (minimum 12-month window)

- Sampling: call an LLM API directly.
- Roots: take paths as tool parameters.
- Logging primitive: use stderr or OpenTelemetry.
- HTTP+SSE transport: use Streamable HTTP.
- Dynamic Client Registration: use Client ID Metadata Documents.

Verified against the [2026-07-28 changelog](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
(SEP-2567, SEP-2575, SEP-2577, SEP-2596) and
[PR #2858](https://github.com/modelcontextprotocol/modelcontextprotocol/pull/2858)
for DCR. `includeContext` values `thisServer`/`allServers` are deprecated too.

## Host adoption

Major hosts still negotiate earlier revisions and use DCR (see
`host-compatibility.md`). Support 2025-11-25 alongside 2026-07-28.

## Extensions worth knowing

| Extension | Status | Use |
|---|---|---|
| `io.modelcontextprotocol/tasks` | Official | Long-running work |
| Server Cards (SEP-2127) | Final, extensions track; SDK support experimental | Discovery before connecting: card at `<streamable-http-url>/server-card`, domain index at `/.well-known/ai-catalog.json`. No credentials, topology or per-user data; no tools. `server/discover` wins on conflict. |
| `io.modelcontextprotocol/oauth-client-credentials` | Official | Headless clients; JWT assertions (RFC 7523) over secrets |
| `io.modelcontextprotocol/enterprise-managed-authorization` (SEP-990, ID-JAG) | Official; Okta, Descope, Stytch available | Enterprise SSO-driven access without per-user consent |

Annotation proposals under discussion, not adopted: `sensitiveHint`/`privateHint`
(SEP-1913), `secretHint` (SEP-1560), `unsafeOutputHint` (SEP-1561), `trustedHint`
(SEP-1487) ([tool annotations IG](https://modelcontextprotocol.io/community/interest-groups/tool-annotations.md)).
