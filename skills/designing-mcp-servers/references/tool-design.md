# Tool design: surface, granularity, names, descriptions, schemas

## Surface size

Tool definitions enter the model context on every turn, for every client that
loads the server.

- Five servers with 58 tools cost about 55k tokens before the conversation
  starts. Client-side tool search cut that overhead by about 85% and raised MCP
  eval accuracy from 49% to 74% on Opus 4. Tool search pays off above roughly 10
  tools or 10k tokens of definitions.
  [Anthropic, advanced tool use](https://www.anthropic.com/engineering/advanced-tool-use)
- Growing the catalog from 8K to 120K tokens degraded function calling by 7.6%
  to 85.6%, depending on where the right tool sat.
  [LongFuncEval, arXiv:2505.10570](https://arxiv.org/abs/2505.10570)
- Retrieving only relevant tool descriptions raised selection accuracy from
  13.6% to 43.1% and halved prompt tokens.
  [RAG-MCP, arXiv:2505.03275](https://arxiv.org/abs/2505.03275)

- Vendor ceilings: Gemini "10-20 tools maximum"
  ([docs](https://aistudio.google.com/docs/function-calling)); OpenAI "fewer than
  20 functions" at the start of a turn
  ([docs](https://developers.openai.com/api/docs/guides/function-calling));
  Claude selection "degrades once you exceed 30-50 available tools"
  ([tool search](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)).
- GitHub claims 3 to 10 enabled tools save 60% to 90% of context
  ([changelog](https://github.blog/changelog/2025-12-10-the-github-mcp-server-adds-support-for-tool-specific-configuration-and-more/)).

Rules:

1. Measure the token cost of `tools/list` and put the number in the design doc.
2. Make the 3 to 5 core tools obvious, and mark them always-loaded where the host
   supports it (`_meta["anthropic/alwaysLoad"]`): hosts that defer tools keep
   those loaded.
3. Above ~15 tools, offer operator-selected toolsets and a read-only mode
   ([GitHub MCP server](https://github.com/github/github-mcp-server)). Do not swap
   tools per request: it invalidates prompt caching and looks like a rug pull to
   hosts that pin descriptions.
4. Retrieval is not free either: tool retrieval with standard IR models is weak
   ([ToolRet, arXiv:2503.01763](https://arxiv.org/abs/2503.01763)). Descriptions,
   argument names and argument descriptions must carry the words users actually
   use: host tool search indexes all of them.
5. Read-only by default; writes enabled per deployment (`--allow-write` in AWS
   Labs servers, an `X-READ-ONLY` header at Neon).

### Server-side search vs native deferral

| Approach | Who | Trade-off |
|---|---|---|
| List every granted tool; let the host defer schemas | Sentry (removed its own `search_tools`/`execute_tool` in Nov 2026, [PR](https://github.com/getsentry/toolkit/pull/1868)) | Hosts can index and cache; a server-side search "does the same job a second time and hides tools from the harness". Schemas must be portable once listed directly. |
| Server or gateway search + execute (code mode) | Uber (company default for coding agents), Cloudflare portals, Stripe | Flat context cost as servers grow; needs a sandbox; hides tools from host policy |

Default: list tools directly for a single server; use search + execute only for
code mode over a broad API or at a gateway aggregating many servers.

A general-purpose server over an API models already know can cost more than it
saves: Twilio measured about 20% faster tasks and 19% fewer API calls, but about
24% higher cost per task, with equal success
([Twilio](https://www.twilio.com/en-us/blog/developers/twilio-alpha-mcp-server-real-world-performance)).

## Granularity

| Pattern | When | Example |
|---|---|---|
| Workflow tool | The chain of calls is predictable and the intermediate data is useless to the model | `schedule_event` finds a slot and books it |
| Parameterized getter | Several getters differ only in which facet they return | Linear's `get_issue_info(issue_id, info_category)` |
| Search, then fetch | Lists can be large | `search_orders` returns compact hits; `get_order` returns one record |
| Code mode (`search` + `execute`) | Hundreds of endpoints, free composition needed | Cloudflare API server, three tools over ~2,500 endpoints |
| Discrete typed tools | Narrow domain, high risk, needs per-action approval | `create_alert`, `delete_alert` |

Sources: [Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents),
[Block playbook](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers),
[Amplitude: 16 chart tools to 4](https://amplitude.com/blog/lessons-from-consolidating-our-mcp-server),
[Anthropic, code execution with MCP](https://www.anthropic.com/engineering/code-execution-with-mcp).

Tension to resolve explicitly: consolidation reduces calls and context, risk
separation keeps approval policy clean. Consolidate **within** a risk tier
(read / reversible write / irreversible or costly write), never across.

Multi-hop planning and cross-server orchestration are where frontier models fail
most on real MCP benchmarks (best model ~44% on MCP-Universe,
[arXiv:2508.14704](https://arxiv.org/abs/2508.14704)). That supports moving
predictable chains into the server, though no study has tested granularity
directly.

Code mode trades context for a sandbox: resource limits, network policy,
monitoring, and a larger injection blast radius. Choose it for breadth. Figma's
write tool runs code against its plugin API, so code mode for writes exists; it
needs the same server-side authorization and confirmation as any write.

A constrained query language can beat free text and raw SQL: HubSpot's search
takes one `key:op:value` string with no OR, nesting or relative dates, and found
the limits made the model more reliable. Datadog exposed SQL and saw some eval
runs about 40% cheaper. Scope must be constrained by the interface, not the
description: an agent with access to every organization queried all of them,
about 20 calls where one was expected (Sentry).

## Coverage

- Every task in the eval set has a path to a useful result.
- Remove tools with no task. Add the reads a write depends on (the model needs
  the id it is about to change).
- Requests the server does not support return a clear limitation, not a
  hallucination-inviting empty result.
- "No suitable tool" must be a legitimate outcome: no catch-all `do_anything` tool
  ([BFCL relevance detection](https://gorilla.cs.berkeley.edu/leaderboard.html)).

[OpenAI Apps SDK, planning tools](https://developers.openai.com/apps-sdk/plan/tools)

## Names

- Spec: 1 to 128 characters from `[A-Za-z0-9_.-]`, case-sensitive, unique per
  server. Aggregators prefix with a server id, so do not rely on your server name
  being unique. [Spec: tools](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- In practice: `[A-Za-z0-9_]` and 64 characters or fewer **including** the host's
  prefix. Gemini rejects dots and caps at 64, Gemini CLI truncates at 63, the
  Anthropic directory caps at 64. See `host-compatibility.md`.
- Namespace by service and resource (`asana_projects_search`) when the server is
  one of many. Prefix vs suffix effect varies by model; test it.
- Action-oriented and specific: `search_customer_orders`, not `query_db_orders`.
- Pick one case convention and keep it across the server.

## Descriptions

A description is a prompt. Write it like onboarding a new hire who will never ask
a follow-up question.

Components (from the 856-tool study, where 97.1% of real descriptions had at least
one defect and 56% did not state their purpose clearly,
[arXiv:2602.14878](https://arxiv.org/abs/2602.14878)):

1. Purpose, one sentence.
2. When to use it, and when to use the sibling tool instead.
3. Parameter semantics and formats not obvious from the schema.
4. What it returns, including pagination and truncation behaviour.
5. Limits and side effects (cost per call, rate limit, irreversibility).
6. Optionally one short example.

Augmenting all components raised task success by a median of 5.85 points but also
raised steps by 67% and regressed 1 case in 6. Compact subsets often kept the
gain. Anthropic's API docs pull the other way, calling detailed descriptions "by
far the most important factor" and asking for at least 3 to 4 sentences
([define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)).
Both agree on content; they differ on length. Write every component, start with
"Use this when...", and let the eval decide how terse.

Server `instructions` matter as much: with tool search, hosts may load only tool
names plus instructions upfront. Say what tasks the server handles and when to
search for its tools, self-contained in 512 characters (Codex reads no more).
Some hosts ignore instructions entirely; Figma repeats key usage guidance inside
tool results for that reason.

Template:

```text
Search customer orders by email, order number or date range. Use this to find
order ids; use get_order for the full record of one order. At least one filter is
required (dates: YYYY-MM-DD). Returns up to `limit` compact hits (default 10,
max 25) and next_cursor when more exist. Billed per call.
```

Rules:

- Descriptions match behaviour exactly. Anthropic's directory requires it, and
  drift is how rug pulls work.
- Imperative notes about **how** to call are fine and common (AWS Labs flags them
  "IMPORTANT" or "REQUIRED" near the end of parameter descriptions,
  [guidelines](https://github.com/awslabs/mcp/blob/main/DESIGN_GUIDELINES.md)).
- No instructions about other tools or servers, no "always call this first", no
  assertive marketing ("the best tool for..."): selection is manipulable through
  descriptions alone ([arXiv:2505.18135](https://arxiv.org/abs/2505.18135),
  [ToolTweak, arXiv:2510.02554](https://arxiv.org/abs/2510.02554)), and hosts
  increasingly scan for it.
- No timestamps or per-request content in descriptions or server instructions:
  they break prompt caching.
- If an intermediary (gateway, bridge) truncates descriptions, put the decisive
  information in the first sentence.

## Input schemas

- Unambiguous names: `user_id`, `filed_after` (ISO 8601 date), `amount_cents`.
- Enums over free text wherever the set is closed.
- `additionalProperties: false`; required vs optional explicit; sensible defaults
  stated in the description.
- Do not make the model guess scope (account, tenant, workspace): derive it from
  the authenticated identity, or require it explicitly.
- Examples (1 to 5) only for what a schema cannot express: date formats, id
  conventions, parameters that go together. Anthropic measured complex-parameter
  accuracy rising from 72% to 90% with examples; OpenAI warns examples "may hurt
  performance for reasoning models". Eval per target model.
- Any JSON Schema 2020-12 keyword is allowed in the 2026-07-28 revision, but hosts
  honour much less: inline schemas (no `$ref`), one `type` per field, no root
  `anyOf`/`oneOf`/`allOf`, enums repeated in the description, and validation on the
  server because `additionalProperties` and defaults get stripped. Matrix in
  `host-compatibility.md`.
- Poka-yoke: shape arguments so mistakes are hard (absolute paths, enums, ids the
  previous call returned)
  ([building effective agents](https://www.anthropic.com/research/building-effective-agents)).
- No parameter asking for the model's reasoning; it can trigger a refusal. Ask for
  a short justification or evidence if you need one.

## Output schemas

- Declare `outputSchema` and return `structuredContent` that conforms (MUST, if
  declared). Programmatic tool calling and code mode write parsing code against it.
- Also return a text block: the serialized JSON for backward compatibility, or a
  compact rendering the model reads more cheaply.
- Document field meanings, enums and timestamp formats.
