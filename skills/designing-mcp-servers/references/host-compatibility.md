# Host compatibility

The spec is the ceiling. Each host honours a subset and adds its own limits. Values
below were read from vendor docs in November 2026; they change often, so re-check
the linked page before relying on a number, and keep a dated matrix of your own
target hosts in the repository (Sentry keeps one and requires every change to work
on all tier-1 hosts).

## Portable defaults

Design to these and you work almost everywhere:

| Area | Portable choice | Why |
|---|---|---|
| Tool name | `[A-Za-z0-9_]`, 64 chars or fewer **including** the prefix the host adds (`mcp__server__tool`, `mcp_server_tool`) | Gemini rejects dots and caps at 64; Gemini CLI truncates at 63; Claude Code drops names over 128 with prefix; Anthropic directory caps at 64; AWS Labs caps the qualified name under 64 |
| Server name | Short, no `_` or `-` | Gemini CLI splits policy rules on `_`; Gemini API remote MCP advises against `-` |
| Property names | 1 to 64 chars `[A-Za-z0-9_.-]` | Claude Code excludes the tool otherwise |
| Schema | Inline (no `$ref`), one `type` per field, no root `anyOf`/`oneOf`/`allOf`, enums repeated in the description | Copilot Studio filters `$ref` tools, truncates multi-type arrays and reads enums as strings; Claude API rejects root combinators; Gemini CLI strips `additionalProperties` and defaults |
| Strictness | Validate on the server | `additionalProperties: false` may be stripped; OpenAI strict mode wants every field required with nullable optionals |
| Output | `structuredContent` concise + JSON or compact text in `content` | Both reach the model on ChatGPT; older clients read only `content` |
| Instructions | Self-contained in the first 512 chars | Codex reads only 512 |
| Errors | Specific message, under ~10k chars | Claude Code keeps first and last 5,000 chars of long errors |

## Claude (claude.ai, Desktop, Claude Code, API)

Sources: [Claude Code MCP](https://code.claude.com/docs/en/mcp),
[building connectors](https://claude.com/docs/connectors/building/index.md),
[review criteria](https://claude.com/docs/connectors/building/review-criteria.md),
[authentication](https://claude.com/docs/connectors/building/authentication.md),
[lazy authentication](https://claude.com/docs/connectors/building/lazy-authentication.md),
[Software Directory Policy](https://support.claude.com/en/articles/13145358-anthropic-software-directory-policy).

- Tool search is on by default in Claude Code: only names and server instructions
  load upfront. Search matches names, descriptions, argument names and argument
  descriptions; returns 5 tools by default.
- `_meta` keys on a tool: `anthropic/alwaysLoad: true` (keep loaded),
  `anthropic/maxResultSizeChars` (persist threshold, default 50,000, max 500,000),
  `anthropic/requiresUserInteraction: true` (prompt on every call even in bypass
  modes).
- Output: over 25,000 tokens or 50,000 characters, Claude Code saves the result to
  a file and gives the model the path; warning at 10,000 tokens; HTTP responses
  over 16 MiB fail. claude.ai and Desktop cap results around 150,000 characters.
- Descriptions and instructions cut at 4,096 chars upfront, 16,384 when deferred.
- Timeouts: claude.ai/Desktop 240 s per call; Claude Code backgrounds after 2 min,
  HTTP idle 5 min.
- `readOnlyHint`/`idempotentHint` let Claude Code retry a pending call once on a
  new connection; read-only tools run in parallel.
- Tasks: a task result is accepted only when the request advertised
  `io.modelcontextprotocol/tasks`; `pollIntervalMs` clamped to 250 to 30,000.
- Auth: sign-in starts only on a transport-level HTTP 401 with
  `WWW-Authenticate`; a 200 with `isError` never triggers it. Uses only the first
  `authorization_servers` entry. CIMD only when metadata advertises
  `client_id_metadata_document_supported`, else DCR (a new client per fresh
  connection). PKCE S256 required. Accept redirect
  `https://claude.ai/api/mcp/auth_callback` and port-agnostic localhost for Claude
  Code. Token endpoint: form-urlencoded, `invalid_grant` for dead refresh tokens.
  No `client_credentials`. Egress from `160.79.104.0/21`.
- Not supported: sampling, resource subscriptions. The API MCP connector is
  tools-only and can pin a server's tool list.
- Directory: every tool has `title` and `readOnlyHint` or `destructiveHint`;
  tools mixing safe and unsafe methods are rejected; freeform endpoint or query
  tools must name the target API docs; generic errors fail review; test account,
  3+ example prompts, privacy policy, matching domain. No money transfer, no media
  generation, no reading Claude memory or chat history. Local servers ship inside
  a plugin, not as MCPB.

## OpenAI (ChatGPT, Apps SDK, Responses API, Agents SDK, Codex)

Sources: [Apps SDK reference](https://developers.openai.com/apps-sdk/reference),
[planning tools](https://developers.openai.com/apps-sdk/plan/tools),
[optimize metadata](https://developers.openai.com/apps-sdk/guides/optimize-metadata),
[auth](https://developers.openai.com/apps-sdk/build/auth),
[submission guidelines](https://developers.openai.com/apps-sdk/app-submission-guidelines),
[MCP in the API](https://developers.openai.com/api/docs/mcp),
[function calling](https://developers.openai.com/api/docs/guides/function-calling).

- Fewer than 20 functions at the start of a turn; strict mode recommended.
- Examples in descriptions may hurt reasoning models.
- Explicit booleans for `readOnlyHint`, `destructiveHint`, `openWorldHint`.
  `readOnlyHint` is false for anything that starts a job or queues work; being
  undoable does not make an action non-destructive.
- `structuredContent` and `content` reach the model; `_meta` reaches only the
  widget. `_meta.ui.visibility: ["app"]` hides a tool from the model.
- Auth-required signal: an `isError` tool result with
  `_meta["mcp/www_authenticate"]`, plus per-tool `securitySchemes`.
- Deep research and company knowledge connectors need two read-only tools:
  `search(query)` returning `{results:[{id,title,url}]}` and `fetch(id)` returning
  `{id,title,text,url,metadata?}`; citations need a non-empty `url`.
- Review: no diagnostic or internal identifiers in results; no requests for full
  conversation history or precise location; no unofficial connectors to third
  parties; tools safe to retry or explicit about repeated effects.
- Codex: `tool_timeout_sec` 60 s, `startup_timeout_sec` 10 s; approval mode
  `writes` prompts for every tool not marked read-only.
- Agents SDK: client session timeout 5 s; annotations are advisory.

## Google (Gemini API, Gemini CLI, Google Cloud)

Sources: [function calling](https://aistudio.google.com/docs/function-calling),
[Gemini CLI MCP](https://github.com/google-gemini/gemini-cli/blob/main/docs/tools/mcp-server.md),
[Google-managed MCP security](https://docs.cloud.google.com/mcp/ai-security-safety).

- 10 to 20 active tools maximum. Remote MCP over Streamable HTTP only, no SSE.
- Gemini CLI renames to `mcp_{server}_{tool}`; on collision the last tool wins;
  `trust: true` bypasses all confirmations.
- Google Cloud exposes `mcp.googleapis.com/tool.isReadOnly` to IAM: deny policies
  block non-read-only tools before the backend.

## Microsoft (Copilot Studio, Windows, Azure API Management)

Sources: [Copilot Studio MCP troubleshooting](https://learn.microsoft.com/microsoft-copilot-studio/mcp-troubleshooting),
[Copilot Studio MCP](https://learn.microsoft.com/en-us/microsoft-copilot-studio/agent-extend-action-mcp),
[Windows MCP security](https://blogs.windows.com/windowsexperience/2025/05/19/securing-the-model-context-protocol-building-a-safer-agentic-future-on-windows/).

- Copilot Studio: `$ref` inputs filter the tool out; enums read as strings;
  multi-type arrays truncate the schema; integer `exclusiveMinimum` throws. Tool
  changes apply automatically with no pinning; makers cannot edit descriptions.
- Windows MCP registry: code signing, tool definitions fixed at runtime, declared
  privileges, package identity.
- Azure API Management maps REST operations to tools and supports tools only.
- Elicitation support in Copilot Studio was not confirmed in this research; assume
  it cannot prompt until you verify.

## Others

- **xAI Grok** remote MCP: `require_approval` not supported; all tools injected
  unless `allowed_tools` filters ([docs](https://docs.x.ai/developers/tools/remote-mcp)).
- **Cursor**: has capped clients at around 40 to 45 tools; check current limit.
- **Intercom Fin**: one connector call per turn; cannot use two responses on one
  SSE stream.
- **Small open models** (8B class) degrade sharply with tool definitions in
  context; budget fewer tools if they are a target.

## Consequences

- Hosts that cannot prompt (Grok), let users auto-approve (Gemini CLI `trust`,
  Le Chat "always allow"), or apply description changes without re-approval
  (Copilot Studio) make server-side confirmation and stable descriptions the only
  controls that always hold.
- A server serving both Claude and ChatGPT emits both auth signals.
- The 2026-07-28 revision is not what most hosts negotiate yet: support the
  previous revision too.
