---
name: designing-mcp-servers
description: >
  Use when designing, building, reviewing or operating an MCP (Model Context
  Protocol) server, an internal MCP gateway or catalog, or deciding whether to
  expose an API, database or product to AI agents at all. Triggers: "MCP server",
  "expose our API to Claude/ChatGPT/Cursor/Gemini", "turn these endpoints into
  tools", "tool design", "tool descriptions", "too many tools", "agent picks the
  wrong tool", "tool output too large", "remote MCP", "streamable HTTP", "MCP
  OAuth", "token passthrough", "tool poisoning", "prompt injection via tool
  results", "lethal trifecta", "rule of two", "readOnlyHint", "elicitation",
  "structuredContent", "outputSchema", "code mode", "MCP gateway", "MCP registry",
  "MCP evals", "MCP observability", FastMCP, mcp-go, @modelcontextprotocol/sdk.
  Also for reviewing an MCP design doc, RFC or pull request.
license: MIT
---

# Designing MCP Servers

An MCP server is an interface for a model, not for a programmer. The model reads
every tool name and description, has a small context budget, cannot ask what a
field means, and will act on any text a tool returns. Most bad MCP servers are a
REST API re-exported one endpoint per tool. Most dangerous ones put private data,
untrusted content and a way to act or send data out in reach of one agent.

Work through the decisions below in order. Each has a reference with the rules,
the why and the sources. `references/evidence.md` grades each practice: tool
count, description quality, bounded outputs and design-level injection
containment are well supported by research; granularity, naming and auth UX are
practitioner guidance.

Every host (Claude, ChatGPT, Codex, Gemini, Copilot Studio, Cursor, Grok)
honours a different subset of the spec. Before fixing names, schemas, limits or
auth signals, read `references/host-compatibility.md`.

## Decision 0: should this be an MCP server at all?

| Situation | Better fit |
|---|---|
| A coding agent on a developer machine, with a well-documented CLI | The CLI plus a skill |
| Procedural knowledge, no live data or side effects | A skill or a doc |
| A popular public API the models already know well | Often nothing: measured MCP gains can be smaller than the added cost |
| The capability is itself an agent that plans and keeps multi-turn state | A2A, or one MCP tool that runs your agent behind it (you pay its cost) |
| A broad API (hundreds of endpoints) agents must compose freely | MCP in code mode: `search` + `execute` over a typed API, in a sandbox |
| A narrow, high-value or high-risk domain, used from hosted clients | MCP with discrete, typed, annotated tools |
| One agent you own, in one codebase | Plain function tools. MCP pays off with several clients. |
| The server only wraps a remote API | A remote server, not a local one |

## Decision 1: tools come from tasks, not from endpoints

1. Write 20 to 50 realistic tasks first, each with a verifiable outcome, plus
   negative prompts where the server must not be used. They become the eval set.
2. Derive tools from what the tasks need. Consolidate a predictable chain into one
   tool (`schedule_event`, not `list_availability` + `create_event`).
3. Keep each tool at **one risk tier**: read, reversible write, irreversible or
   costly write. Consolidate within a tier, never across. A catch-all
   `api_request(method=...)` mixing reads and writes fails directory review.
4. Leave out billing, credentials, user and permission administration.
5. Ship read-only by default; writes are an explicit opt-in per deployment.
6. Budget the surface. Vendor ceilings: Gemini 10 to 20 active tools, OpenAI under
   20, Claude selection degrades past 30 to 50. Measure `tools/list` in tokens,
   keep core tools obvious (and marked always-loaded where the host supports it),
   offer operator-selected toolsets. Do not swap tools per request.
7. Server-side `search_tools`/`execute_tool` vs native client deferral is a live
   split: major harnesses now defer schemas themselves, and a server-side search
   hides tools from them. Use server-side search only for code mode or at a gateway
   that aggregates many servers.

Details: `references/tool-design.md`.

## Decision 2: names, descriptions, schemas and instructions

- Name: action oriented, unique, `[A-Za-z0-9_]`, and **64 characters or fewer
  including the server prefix** hosts add. The spec allows 128 and dots; several
  hosts do not.
- Server `instructions`: what category of tasks the server handles and when to
  search for its tools, self-contained in the first 512 characters. With tool
  search on, hosts may load only names and instructions upfront.
- Description: start with "Use this when...", say when **not** to (name the
  sibling), parameter formats, return shape, limits, side effects, cost. Put
  decisive information and search keywords in the first sentence; hosts truncate.
  Length is contested (Anthropic asks for 3 to 4 sentences minimum, research shows
  more text can regress): let the eval decide.
- Imperative notes about how to call ("IMPORTANT: dates are YYYY-MM-DD") are fine.
  Language that steers selection ("always use this tool first", "the best tool
  for") is not.
- Input schema: unambiguous names, enums repeated in the description, a single
  `type` per field, no `$ref`, no `anyOf`/`oneOf`/`allOf` at the root. Clients
  strip `additionalProperties` and defaults, so validate on the server. No
  parameter that asks for the model's reasoning.
- Output: `outputSchema` + `structuredContent`, concise, plus a compact text block.
- Everything in `tools/list` (names, schemas, descriptions) and every error string
  is prompt text and an injection surface: reviewed, versioned, never built from
  data, never mentioning other servers' tools.

## Decision 3: outputs and errors

- Bound every response: cursor pagination by **token budget**, not record count;
  server-side filters; field projection; `response_format: concise | detailed`.
  Announce truncation and how to narrow.
- Format is measurable: CSV or YAML can halve tokens against JSON for tabular or
  nested data. Pick by eval.
- Stable, human-meaningful identifiers the next call accepts.
- Large artifacts as `resource_link` or page ranges; never inline base64.
- Business and validation failures: `isError: true` with a fix ("`due_date` must
  be YYYY-MM-DD; got 05/11/2026", "unknown field `stauts`; did you mean
  `status`?"). JSON-RPC errors only for malformed calls. No silent empty results.
- No stack traces, upstream URLs, tokens, trace or request ids in results.

Details: `references/outputs-and-errors.md`.

## Decision 4: transport, state and primitives

- Local: stdio; secrets from the OS keyring, or an environment variable scoped to
  that one server and never inherited from the shell. Remote: Streamable HTTP,
  stateless, horizontally scaled.
- Cross-call state uses opaque handles bound to the authenticated user.
- Tools are the primitive every client supports. Resources and prompts are
  optional extras.
- Long-running work: accept fast, return a task handle, but check the host
  supports the tasks extension and its timeouts; consuming agents give up on
  polling, so prefer finishing within the host's limit when you can.
- Target spec revision and SDK stated. 2026-07-28 made the core stateless and
  deprecated sampling, roots, logging, HTTP+SSE and DCR, but major hosts still
  negotiate older revisions: support both. `references/spec-baseline.md`.

## Decision 5: authentication and authorization

- Remote server: OAuth 2.1 resource server (Protected Resource Metadata, audience
  validation, 401 + `WWW-Authenticate`, 403 `insufficient_scope`). Inside a company
  that owns the whole stack, a gateway that validates SSO identity can stand in,
  provided each server still checks identity and authorization per call.
- **No token passthrough.** Use token exchange (RFC 8693) or an internal
  credential scoped to the same tenant and user.
- Mark downstream calls as agent-initiated (session tags, a dedicated MCP scope,
  a distinct client id) so upstream policy and audit can tell agent from human.
- Scopes per tool, minimal, step-up. Tenant id enforced at the storage layer.
  Another tenant's resource returns the same error as a missing one.
- Headless clients: OAuth client credentials with JWT assertions over static API
  keys. Enterprise customers: Enterprise-Managed Authorization (ID-JAG).
- Hosts signal "sign in" differently (HTTP 401 vs a tool result with
  `_meta["mcp/www_authenticate"]`). Support each target host.

Details: `references/transport-and-auth.md`.

## Decision 6: security review (before writing code)

1. **Rule of Two / lethal trifecta table.** Per tool and per likely pair: reads
   private data? ingests untrusted content? **changes state or sends data out?**
   Three yeses in one tool or a common pair means redesign: split, remove the
   capability, or require human confirmation with parameters that cannot come from
   untrusted text. A product requirement unsafe as written ("email any address")
   becomes a restricted variant, with the original recorded as rejected. For "no
   human in the loop" automation, the agent proposes and a deterministic server
   policy decides (pattern in `references/security.md`).
2. Mark untrusted content in outputs (delimiters with provenance; datamarking).
3. Annotate every tool explicitly; unset hints mean worst case, and gateways now
   enforce `readOnlyHint` as policy, so a wrong hint is a security bug.
4. Confirmation of irreversible or costly actions lives on the server. Several
   hosts cannot prompt or let users auto-approve. Use elicitation; without it,
   fail closed or hand the user a console URL to approve out of band. A token the
   model passes back is not confirmation. Prefer reversible designs (soft delete,
   undo window). Confirm rarely, or users stop reading.
5. Validate every input; no shell, `eval` or string-built SQL; never pass
   user-supplied `command`/`args` to a stdio launcher; guard URL fetches against
   SSRF; authenticate tool execution even if the catalog is public.
6. Rate limit and cost budget per tenant. For billed tools, state the price, return
   what was consumed, and decide with product whether failures, retries and
   repeats are billed.

Details: `references/security.md`.

## Decision 7: evals, tests and operation

- Eval suite from Decision 1 (direct, indirect and negative prompts), on several
  models and hosts, with distractor tools. Gates every change to a name,
  description, schema or default. Change one field at a time. Read transcripts.
- Contract tests (valid, invalid, unauthorized, cross-tenant canaries), a
  `tools/list` snapshot, `@modelcontextprotocol/conformance` in CI, injection
  fixtures planted in the data.
- OpenTelemetry MCP conventions; append-only audit log of every call; detection on
  call-volume anomalies, shell metacharacters in arguments, description changes.
- Names, schemas and descriptions are a public API: additive in place, breaking as
  a new tool name with a deprecation window, description changes approved by the
  owner as a diff.

Details: `references/testing-and-operations.md`. Running many servers for a
company (registry, gateway, default-off, review): `references/platform-governance.md`.

## Review checklist

Each "no" is a finding.

- [ ] Decision 0 answered, with the alternative named
- [ ] Tools derived from written tasks; no admin, billing or credential tools
- [ ] One risk tier per tool; read-only by default; `tools/list` measured in tokens
- [ ] Names 64 chars or fewer with prefix; portable schemas; server-side validation
- [ ] Descriptions say when and when not, return shape, cost
- [ ] Lists paginated by token budget; truncation announced; errors carry a fix
- [ ] Auth: audience checked, no passthrough, agent calls distinguishable upstream
- [ ] Rule-of-Two table written per tool; untrusted content marked
- [ ] Annotations explicit and correct; irreversible actions confirmed server-side
- [ ] Rate limit and cost budget per tenant
- [ ] Eval suite gates description and schema changes
- [ ] Conformance, `tools/list` snapshot, OTel, audit log
- [ ] Target spec revision, SDK and host matrix stated

## Common mistakes

| Mistake | Fix |
|---|---|
| One tool per REST endpoint | Tools per user task; consolidate predictable chains |
| `get_all_*` / page size in records | Filters, cursor, token-budget pages, `response_format` |
| Description says what, not when | "Use this when / not when", sibling names, return shape |
| `$ref`, root `anyOf`, 100-char names | Portable schema and names; validate on the server |
| Forwarding the user's token upstream | Token exchange or internal tenant-scoped credential |
| Trusting the client prompt for safety | Server-side confirmation; fail closed |
| Raw third-party text next to a write or send tool | Split tools, mark content, confirm |
| Changing descriptions without an eval | Version, eval, owner-approved diff |
| Building on sampling, roots, SSE or DCR only | Deprecated in 2026-07-28; see spec baseline |
