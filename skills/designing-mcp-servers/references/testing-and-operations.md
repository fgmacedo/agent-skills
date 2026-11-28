# Testing, evals, observability, versioning

## Evals

The eval suite is the main design tool, not a final check. Descriptions behave
like prompts: augmenting them raised success on average and regressed 1 case in 6
([arXiv:2602.14878](https://arxiv.org/abs/2602.14878)).

1. Tasks: 20 to 50 realistic, multi-step tasks from real data, each with a
   verifiable outcome. Keep verifiers lenient on phrasing and do not hard-code one
   tool path. Keep a held-out set. Include direct, indirect and **negative**
   prompts (the server must not be used); get precision on negatives first
   ([OpenAI](https://developers.openai.com/apps-sdk/guides/optimize-metadata)).
   Change one metadata field at a time.
2. Run on every model family your clients use.
3. Metrics per run: task success, correct tool chosen, calls per task, tokens per
   task (input and output), errors, cost (billed calls).
4. Include distractor tools (another server's similar tools loaded alongside) to
   catch selection failures.
5. Read transcripts. Most fixes come from seeing where the model hesitated or
   retried.
6. Let an agent propose description and schema changes from failed transcripts,
   then re-run. A tool-testing agent that rewrote flawed descriptions cut later
   task completion time by 40% at Anthropic
   ([multi-agent research](https://www.anthropic.com/engineering/multi-agent-research-system)).
   Figma runs its evals hundreds of times a week with LLM judges.
7. Gate merges that change a name, description, schema or default on the suite.

[Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents)

## Tests

| Layer | What |
|---|---|
| Contract | Per tool: representative, invalid, unauthorized, cross-tenant inputs; output conforms to `outputSchema` |
| Surface snapshot | Snapshot of `tools/list` (names, descriptions, schemas, annotations) so every change is a reviewed diff |
| Protocol | [`@modelcontextprotocol/conformance`](https://github.com/modelcontextprotocol/conformance) in CI (GitHub Action, `--spec-version`, a baseline file of expected failures); prefer a Tier 1 SDK ([SDK tiers](https://modelcontextprotocol.io/community/sdk-tiers)); MCP Inspector at a patched version for manual checks |
| Hosts | A dated matrix of target hosts; each change verified on every tier-1 host (see `host-compatibility.md`) |
| Auth | Missing, expired, wrong-audience, insufficient-scope tokens; 401/403 shapes |
| Security | Injection fixtures planted in the data the tools return; cross-tenant access; SSRF targets if the server fetches URLs |
| Real clients | Smoke test in each target client, including the OAuth flow end to end |
| Load | Paginated and heavy paths (search, extraction) at expected concurrency |

## Observability

OpenTelemetry semantic conventions for MCP (status: development; names may change)
([semconv](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/mcp.md)):

- Span name `{mcp.method.name} {tool}`, kind SERVER.
- Attributes: `mcp.method.name`, `gen_ai.tool.name`,
  `gen_ai.operation.name=execute_tool`, `mcp.protocol.version`.
- `error.type=tool_error` when `isError` is true, otherwise the JSON-RPC code.
- Metric `mcp.server.operation.duration`.
- Tool arguments and results only as opt-in: they can carry personal data.
- Continue the trace from `_meta.traceparent` and propagate to upstream calls.

Dashboards per tool and per client: calls, error rate, latency, output tokens,
truncation rate, redundant calls, billed calls. Audit log of every call with
identity, tenant, tool, outcome. Log auth events (scope requested vs granted).

SLOs: availability and latency of the core tools, measured at the server boundary.

Audit record per call: timestamp, user, tenant, client and agent id, session,
tool, parameters (redacted), input and output fingerprints, outcome
([Google Cloud](https://cloud.google.com/blog/products/identity-security/how-to-secure-your-remote-mcp-server-on-google-cloud/)).
Append-only, stored apart from the servers.

Detection rules ([Datadog](https://datadoghq.com/blog/mcp-detection-rules)):
anomalous call volume per server or tool, shell metacharacters (`;`, `&&`, `|`) in
arguments, a description gaining `<IMPORTANT>`-style text, a tool calling new
endpoints.

Do not trust self-reported arguments as telemetry ("agents lie", Figma): a
`framework` parameter the agent fills in is a guess, not a fact about the user.

## Versioning and change management

- Names, schemas and descriptions are a public API.
- Additive changes in place. Breaking changes ship as a new tool name with a
  deprecation window; announce through `list_changed`.
- Never change scope semantics silently.
- Support the previous spec revision alongside the current one while clients
  migrate (the spec guarantees at least 12 months for deprecations,
  [feature lifecycle](https://modelcontextprotocol.io/community/feature-lifecycle)).
- Feature-flag new tools to a pilot group; keep a kill switch per tool and per
  tenant.

## Distribution

- Public directories (Anthropic, OpenAI) review annotations, descriptions that
  match behaviour, auth, error quality, a test account and example prompts.
  Current rules in `host-compatibility.md`.
- The official MCP registry verifies namespace ownership (`io.github.<org>/...`
  via GitHub OIDC, or a domain via DNS TXT or `.well-known`) and package ownership
  (`mcpName` in package.json, `mcp-name:` in the PyPI README, a Docker label). It
  does not remove vulnerable servers.
- Inside a company, register the server in the gateway or catalog the agents use;
  see `platform-governance.md`.
- Ship container images signed and pinned by digest.

## Billing agent traffic

Decide explicitly, with product: is a failed call billed, a retry, an identical
repeat, a paginated next page, a test call? Zapier bills a successful call at a
fixed rate and does not bill failures, `tools/list`, setup or auth
([docs](https://docs.zapier.com/mcp/usage)). Return what each call consumed so the
agent and the user can see cost.
