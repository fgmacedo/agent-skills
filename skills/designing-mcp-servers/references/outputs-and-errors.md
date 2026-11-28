# Outputs, token efficiency and errors

Long tool responses degrade answer retrieval by 7% to 91%
([LongFuncEval, arXiv:2505.10570](https://arxiv.org/abs/2505.10570)). Every byte a
tool returns competes with the task for attention.

## Bounding

| Mechanism | Rule |
|---|---|
| Pagination | Opaque cursor, page sized by **token budget**, not record count ("a log message might be 100 characters or 1 MB", [Datadog](https://www.datadoghq.com/blog/engineering/mcp-server-agent-tools/)). Return `next_cursor` and, if cheap, a total. |
| Filters | Push them to the server: date ranges, text match, status. A filter beats paging through thousands of rows. |
| Projection | Return high-signal fields only. Offer `response_format: "concise" \| "detailed"`; concise used about a third of the tokens in Anthropic's example. |
| Hard cap | Cap each response yourself. Hosts differ: Claude Code moves results over 25k tokens or 50k characters to a file and hands the model a path; claude.ai caps around 150k characters. See `host-compatibility.md`. |
| Truncation notice | When you cut, say so and say how to narrow: `"truncated": true, "hint": "use since= or contains= to narrow"`. |
| Large artifacts | `resource_link` (signed, short-lived URL) or page ranges of extracted text. Never inline base64 or raw HTML. |

Sources: [Anthropic, writing tools for agents](https://www.anthropic.com/engineering/writing-tools-for-agents),
[Block playbook](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers).

Redundant calls in telemetry (the same tool, same arguments, twice in a task)
usually mean the default page size or projection is wrong.

## Identifiers

- Return stable ids that the next call accepts verbatim.
- Prefer human-meaningful identifiers (a case number, a slug) next to opaque ids;
  raw UUIDs and MIME types alone invite hallucinated ids.

## Format

Contested, so decide by eval:

- The spec pushes `structuredContent` + `outputSchema`, and hosts generate typed
  code-mode APIs from `outputSchema`
  ([client best practices](https://modelcontextprotocol.io/docs/2026-07-28/develop/clients/client-best-practices)).
- Block reports models handle Markdown, XML or simple text better than strict
  JSON. Notion moved to Markdown for "content density per LLM token".
- Datadog measured CSV at about half the tokens of JSON for tabular data and YAML
  about 20% less for nested data; format plus trimmed default fields fit about 5x
  more records in the same budget.
- Compact encodings (TOON and similar) cut tokens; measure accuracy before
  adopting one.
- Keep `structuredContent` concise too: on ChatGPT the model reads it verbatim.

Default: structured content for programs, plus a compact text rendering for the
model.

## Untrusted content

Third-party text (documents, emails, issue bodies, support tickets, web pages) can
carry instructions. Return it in clearly delimited fields with provenance
(`"source": "third_party"`), summarize where a summary serves the task, and never
splice it into tool descriptions or error messages. See `security.md`.

## Errors

| Kind | Channel | Example |
|---|---|---|
| Malformed request, unknown tool | JSON-RPC error | `-32602 Invalid params` |
| Validation | Tool result, `isError: true` | `postal_code must have 8 digits; got 7. Example: 01310100` / `unknown field 'stauts'; did you mean 'status'?` |
| Not found / not yours | Tool result, `isError: true`, same message for both | `No case with id X is visible to this account` |
| Empty but valid | Normal result that says it is empty and suggests a next step | `No customers found. Try without accents or search by email.` |
| Rate limit, quota | Tool result, `isError: true`, retry guidance | `Rate limited; retry after 20s` / `Monthly quota reached` |
| Upstream failure | Tool result, `isError: true`, short and retryable | `Search backend unavailable; retry in a minute` |

Rules:

- Say what was wrong, the valid values or format, and what to do next. Structured,
  specific feedback drives recovery; raw errors produce apologies and loops
  (SWE-agent's linted edit alone was worth 18.0% vs 10.3%,
  [arXiv:2405.15793](https://arxiv.org/abs/2405.15793); silent failures are rarely
  detected, [arXiv:2406.19228](https://arxiv.org/abs/2406.19228)).
- Never return an empty success for a failure.
- No stack traces, internal hostnames, upstream URLs (they can carry personal
  data in the path), tokens, SQL, or session, trace and request ids in results.
  Generic errors ("Internal Server Error") fail Anthropic directory review.
- Error strings are prompt text: never echo untrusted input into them verbatim.
- Large images: extract and reference them; inline base64 "rapidly consumed the
  context window" at Figma.

[Spec: tools, error handling](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
