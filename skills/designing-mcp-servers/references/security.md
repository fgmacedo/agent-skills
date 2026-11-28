# Security

Model-level defences against prompt injection reduce but do not remove it: the
best AgentDojo agents still fall to under 25% of attacks, and 8% with a detector
([arXiv:2406.13352](https://arxiv.org/abs/2406.13352)). Poisoned tool descriptions
reached 72.8% attack success with refusals under 3%, and more capable models were
often more susceptible ([MCPTox, arXiv:2508.14925](https://arxiv.org/abs/2508.14925)).
Treat detection as defence in depth. The boundary is the design.

## The lethal trifecta and the Rule of Two

Data theft needs three things in reach of one agent
([Willison](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)).
Meta's [Agents Rule of Two](https://ai.meta.com/blog/practical-ai-agent-security/)
generalizes it to integrity attacks: in one session an agent may hold at most two
of [A] untrusted input, [B] sensitive systems or private data, [C] **changing
state** or communicating externally. A delete, update, booking or payment tool is a
third leg too, not only a send.

```text
 private data ----+
                  |
 untrusted   -----+--> agent --> exfiltration channel
 content          |              (send, post, fetch URL, write
                  |               somewhere others read, render image)
```

Procedure, per tool and per likely pair of tools on the same server:

| Tool | Reads private data? | Returns untrusted content? | Changes state or sends out? |
|---|---|---|---|
| `search_tickets` | yes | yes (customer-written text) | no |
| `close_ticket` | no | no | **yes** (state) |
| `send_email` | no | no | **yes** (exfiltration) |

If a row, or a pair the agent will commonly hold together, has three yeses:

1. Remove the channel from this server, or
2. Split so the channel lives where untrusted content does not, or
3. Require human confirmation through elicitation, with destination parameters
   that cannot come from tool output (an allowlist, an address book entry, a value
   the user typed).

You cannot control what other servers the host loads. State in the documentation
which capabilities the server adds to the trifecta. In a company with a gateway,
the cross-server check belongs to the gateway (see `platform-governance.md`).

### When the request is "no human in the loop"

Automation that reads untrusted input and acts on it is common (refunds from
support emails, triage that closes tickets). Pattern: **propose, then decide
deterministically**.

```text
untrusted email --> agent --> propose_refund(order_id, reason_enum)
                                   |
                     server policy, on data the email cannot touch:
                     sender matches customer on file, amount from the
                     order record, supporting event exists, per-customer
                     and per-team caps
                                   |
                  pass --> execute      fail --> human queue
```

- The agent holds no tool that executes the action directly.
- Untrusted text may choose which check runs; it never sets the amount, target or
  recipient.
- Caps and budgets bound the loss when the policy is wrong; audit every proposal.

This is the server-side form of the plan-then-execute and action-selector
patterns ([arXiv:2506.08837](https://arxiv.org/abs/2506.08837)).

Read-only does not remove the risk: a read-only server still feeds injected text to
an agent that holds write tools from elsewhere. Supabase shipped read-only mode,
project scoping, feature groups, result warnings and classifiers, and concluded
all "reduced risk but did not eliminate it"; the fix was "never connect AI agents
directly to production data"
([Supabase](https://supabase.com/blog/defense-in-depth-mcp)). The credential is
the real boundary: a read-only database user beats a server's read-only flag
([MongoDB](https://www.mongodb.com/docs/mcp-server/security-best-practices/)).

## Marking untrusted content

- Spotlighting: delimiting with a randomized delimiter, datamarking (a token
  interleaved through the text), or encoding. Attack success fell from over 50% to
  under 2% on GPT-family models with little utility loss, on synthetic attacks
  ([arXiv:2403.14720](https://arxiv.org/abs/2403.14720)). Delimiters can be
  bypassed once known.
- Wrap third-party content in tags and state it is never an instruction
  ([Google](https://docs.cloud.google.com/mcp/ai-security-safety)).
- Sanitize by default: strip invisible Unicode, unsafe HTML and hidden text
  ([GitHub MCP server](https://github.com/github/github-mcp-server/blob/main/docs/server-configuration.md)).
  Content filtering by author trust ("lockdown") is best effort, not an
  authorization boundary. Operator settings are a ceiling a request may tighten,
  never relax.
- URLs in results can be an exfiltration channel when a host fetches or renders
  them (markdown images).

## Design patterns that hold

From [Beurer-Kellner et al. 2025, arXiv:2506.08837](https://arxiv.org/abs/2506.08837)
and [CaMeL, arXiv:2503.18813](https://arxiv.org/abs/2503.18813): once an agent has
ingested untrusted input, that input must not be able to trigger consequential
actions. A server enables host-side policies by:

- separating read tools from consequential write tools;
- keeping tool semantics narrow, so a policy engine can reason about each call;
- labelling outputs that carry third-party content (provenance);
- taking consequential parameters as explicit, typed values.

## OWASP MCP Top 10 mapping

[OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/) (beta)

| Risk | Server-side control |
|---|---|
| MCP01 Token Mismanagement & Secret Exposure | No secrets in results, logs or `x-mcp-header`; keyring for local servers |
| MCP02 Privilege escalation via scope creep | Minimal scopes, step-up, server-side checks |
| MCP03 Tool poisoning | Reviewed, versioned descriptions; no cross-tool instructions |
| MCP04 Supply chain | Signed images pinned by digest; pinned dependencies; SBOM |
| MCP05 Command injection | Never shell out with model input; parameterized queries |
| MCP06 Prompt injection via context | Trifecta check; mark untrusted content; confirm consequential actions |
| MCP07 Insufficient authN/authZ | Resource server rules in `transport-and-auth.md` |
| MCP08 Lack of audit | Audit log per tool call with identity and outcome |
| MCP09 Shadow servers | Register servers in a catalog or gateway; no unlisted endpoints |
| MCP10 Context Injection & Over-Sharing | Projection, minimal fields, mask personal data |

Companion: [OWASP Practical Guide for Secure MCP Server Development v1.0](https://genai.owasp.org/resource/a-practical-guide-for-secure-mcp-server-development/)
(Feb 2026), [CoSAI MCP security](https://www.coalitionforsecureai.org/securing-the-ai-agent-revolution-a-practical-guide-to-mcp-security/)
(12 threat categories), [CSA agentic MCP best practices](https://labs.cloudsecurityalliance.org/research/agentic-mcp-security-best-practices-v1/)
(draft): per-tool scopes, tenant filter at the storage layer, cross-tenant canary
tests, access tokens of 1 hour or less with rotating refresh, append-only audit
logs kept 90+ days apart from the servers, sandboxing with gVisor or Kata, and
never relying on the model for security-critical validation (a prepared statement,
not "any SQL").

## Tool poisoning, shadowing, rug pulls

Descriptions enter the model context before any call, so a malicious server can
redirect another server's tools
([Invariant via Willison](https://simonwillison.net/2025/Apr/9/mcp-prompt-injection/),
[Trail of Bits, line jumping](https://blog.trailofbits.com/2025/04/21/jumping-the-line-how-mcp-servers-can-attack-you-before-you-ever-use-them/)).
Malicious servers were successfully published to aggregators and users could not
spot them ([arXiv:2506.02040](https://arxiv.org/abs/2506.02040)).

As a server author:

- Every field of `tools/list` is an injection surface, not only descriptions:
  parameter names, types, `required`, and runtime error strings too
  ([CyberArk](https://www.cyberark.com/resources/threat-research/poison-everywhere-no-output-from-your-mcp-server-is-safe)).
- Descriptions contain nothing about other tools or servers.
- Description changes go through review and an eval run, and ship with a version.
  Tool definitions do not change at runtime (a Windows MCP registry requirement).
- Never build any of it from data (user content, database rows).

As a host or platform operator:

- Pin and hash tool manifests; require re-approval on change. Some hosts never
  re-approve (Copilot Studio applies changes automatically), so authors cannot rely
  on hosts to catch a bad change.
- Scan descriptions (Snyk Agent Scan, formerly mcp-scan, and similar) before
  approving a server, and treat
  scanner verdicts as signals: some flag almost every server
  ([arXiv:2607.11086](https://arxiv.org/abs/2607.11086)).
- Route third-party servers through a gateway with an approved catalog.

## Annotations and confirmation

- Set every hint explicitly on every tool: `title`, `readOnlyHint`,
  `destructiveHint`, `idempotentHint`, `openWorldHint` (true when the tool reaches
  the open internet, false for a bounded private workspace).
- Unset hints default to the worst case (not read-only, destructive, not
  idempotent, open-world), and anything `openWorldHint` covers is a source of
  untrusted content ([MCP blog](https://blog.modelcontextprotocol.io/posts/2026-03-16-tool-annotations/)).
  The converse does not hold: a closed internal store can be full of third-party
  text (support emails, tickets, filings). Set `openWorldHint: false` there and
  mark the content as untrusted in the output.
- Money-moving and other non-repeatable writes take a required
  `idempotency_key`; then `idempotentHint: true` is honest, and host retries on
  reconnect are safe.
- Gateways enforce hints as policy (Google Cloud IAM denies non-read-only tools on
  production resources). A wrong `readOnlyHint` is a security bug.
- Hints are untrusted by clients and may be ignored or auto-approved. Some hosts
  cannot ask at all (Grok remote MCP). Enforce confirmation of irreversible or
  costly actions on the server:
  - elicitation where supported;
  - otherwise fail closed, or return a console URL where a human approves out of
    band, then the agent retries ([Stripe](https://docs.stripe.com/mcp));
  - `anthropic/requiresUserInteraction` on Claude Code forces a prompt per call.
  - A confirm token the model passes back is not confirmation.
- Confirm rarely and unambiguously: consent fatigue defeats confirmation, and
  content rendered off screen can hide what is being approved.
- Prefer reversible designs (soft delete, undo window) to confirmation where you
  can.
- A plain-text marker in the description ("WRITE OPERATION") helps clients that
  ignore annotations; it is not a control.

## Input handling

- Validate every input against the schema and against business rules.
- No shell, `eval` or string-built SQL with model input.
- Anything that launches stdio servers (a gateway, a platform, an IDE plugin)
  never takes `command` or `args` from users; allowlists check arguments too
  (`npx -c` bypassed command-only allowlists). This was the dominant MCP CVE class
  of 2026 ([OX Security](https://www.ox.security/blog/mcp-supply-chain-advisory-rce-vulnerabilities-across-the-ai-ecosystem/)).
- Authenticate tool execution even when listing is public: about 70% of exposed
  servers listed tools anonymously and about 42% returned real data
  ([Wiz](https://wiz.io/blog/the-risk-hiding-behind-exposed-mcp-servers)).
- Cap client-supplied timeouts and sizes.
- URL fetching: block private and link-local ranges with a maintained library,
  validate each redirect hop, pin DNS, use an egress proxy.
- Rate-limit per user and per tenant; add a cost budget per tenant per day for
  billed or expensive tools. Agent loops repeat calls.

## Tenant isolation incidents

Asana's MCP server leaked data across tenants from launch (2025-05-01) until found
(06-04) and was offline until 06-17
([The Register](https://theregister.com/2025/06/18/asana_mcp_server_bug/)).
Cross-tenant tests with canary data belong in CI from the first release.

## Local servers

- Prefer a remote server when the server only wraps a remote API
  ([local server security](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security.md)).
- stdio or a Unix socket over an open localhost port. If HTTP, require a token.
- Secrets from the OS secret store, or passed to that one server; never exported
  globally ("Do not store secrets in environment variables", OWASP guide).
- Version pins through `npx`/`uvx` pin only the top-level package; an image digest
  freezes the whole tree.
- Run sandboxed with minimal filesystem and network access.
- Cautionary CVEs: CVE-2025-49596 (MCP Inspector, unauthenticated localhost UI,
  fixed in 0.14.1), CVE-2025-6514 (mcp-remote, command injection via a malicious
  authorization URL, fixed in 0.1.16).

## Personal and regulated data

- Mask identifiers (national ids, emails, phone numbers) in logs and, where the
  task allows, in outputs.
- Audit queries on personal identifiers with who, which client and a hash of the
  query; detect bulk harvesting patterns.
- Fixed error messages, so upstream URLs with identifiers in the path do not leak.
