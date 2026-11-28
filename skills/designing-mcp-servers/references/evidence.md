# Evidence map

How strongly each practice is backed. Use it when a team pushes back on a rule,
or to decide what to measure yourself. Numbers marked [secondary] came from
summaries rather than the paper; check the PDF before quoting them in a spec.

## Well supported (several independent studies, same direction)

| Practice | Evidence |
|---|---|
| Few tools per context; deferred loading or retrieval for large catalogs | LongFuncEval: 7.6% to 85.6% degradation as the catalog grows from 8K to 120K tokens ([2505.10570](https://arxiv.org/abs/2505.10570)). RAG-MCP: selection 13.6% to 43.1% with retrieval ([2505.03275](https://arxiv.org/abs/2505.03275)). MCP-Zero: 60% to 98% fewer prompt tokens with on-demand tools ([2506.01056](https://arxiv.org/abs/2506.01056)). Less is More: fewer tools, up to 70% less execution time ([2411.15399](https://arxiv.org/abs/2411.15399)). MCPGauge: adding MCP tools lowered accuracy about 9.5% on average [secondary] ([2508.12566](https://arxiv.org/abs/2508.12566)). Anthropic tool search: 49% to 74% on MCP evals ([post](https://www.anthropic.com/engineering/advanced-tool-use)). |
| Complete but compact descriptions, validated by evals | 856 tools: 97.1% with a description defect; augmentation +5.85 pp median success, +67% steps, 1 in 6 regressions ([2602.14878](https://arxiv.org/abs/2602.14878)). EASYTOOL: concise docs, 70% to 97% fewer tokens and better accuracy ([2401.06201](https://arxiv.org/abs/2401.06201)). Docs matched few-shot demos ([2308.00675](https://arxiv.org/abs/2308.00675)). |
| Purpose-built, guarded actions and bounded outputs | SWE-agent ACI 18.0% vs 11.0% shell-only; without the linted edit 10.3% ([2405.15793](https://arxiv.org/abs/2405.15793)). Long tool responses: 7% to 91% degradation ([2505.10570](https://arxiv.org/abs/2505.10570)). |
| Descriptions are an attack surface | MCPTox: up to 72.8% attack success, refusals under 3% ([2508.14925](https://arxiv.org/abs/2508.14925)). Beyond the Protocol: malicious servers published to aggregators, users could not spot them ([2506.02040](https://arxiv.org/abs/2506.02040)). Selection shifts with assertive wording ([2505.18135](https://arxiv.org/abs/2505.18135), [2510.02554](https://arxiv.org/abs/2510.02554)). 1,899 servers: 5.5% with tool poisoning, 7.2% with critical vulnerabilities ([2506.13538](https://arxiv.org/abs/2506.13538)). |
| Contain injection by design, not by detection | Indirect injection ([2302.12173](https://arxiv.org/abs/2302.12173)). InjecAgent 24% to 47% ([2403.02691](https://arxiv.org/abs/2403.02691)). AgentDojo under 25%, 8% with detector ([2406.13352](https://arxiv.org/abs/2406.13352)). CaMeL 77% of tasks with provable security vs 84% undefended ([2503.18813](https://arxiv.org/abs/2503.18813)). Design patterns ([2506.08837](https://arxiv.org/abs/2506.08837)). FIDES information flow control ([2505.23643](https://arxiv.org/abs/2505.23643)). |

## Preliminary

| Practice | Evidence |
|---|---|
| Compose predictable chains in the server | Multi-hop and cross-server orchestration is the main failure: MCP-Universe best 43.7% ([2508.14704](https://arxiv.org/abs/2508.14704)), MCP-Bench ([2508.20453](https://arxiv.org/abs/2508.20453)). Granularity itself never tested. |
| Specific, actionable errors | SWE-agent linter; silent failures go undetected ([2406.19228](https://arxiv.org/abs/2406.19228)); structured feedback recovery figures [secondary]. |
| Code mode for broad APIs | CodeAct up to 20% higher success ([2402.01030](https://arxiv.org/abs/2402.01030)); Anthropic 150k to 2k tokens in one flow ([post](https://www.anthropic.com/engineering/code-execution-with-mcp)). Widens the injection blast radius. |
| Output format affects token cost | Datadog: CSV about half the tokens of JSON, YAML about 20% less for nested data, about 5x more records per budget with trimmed fields ([post](https://www.datadoghq.com/blog/engineering/mcp-server-agent-tools/)). Accuracy not reported. |
| Marking untrusted content | Spotlighting: attack success from over 50% to under 2% on synthetic attacks ([2403.14720](https://arxiv.org/abs/2403.14720)). LlamaFirewall on AgentDojo: 17.6% to 1.75% attack success, utility 47.7% to 42.7% ([2505.03574](https://arxiv.org/abs/2505.03574)). |
| MCP over an API the model knows | Twilio: about 20% faster, 19% fewer API calls, about 24% higher cost per task, equal success ([post](https://www.twilio.com/en-us/blog/developers/twilio-alpha-mcp-server-real-world-performance)). |
| Code mode at a gateway | Cloudflare: 52 tools at 9,400 tokens to 2 tools at about 600 ([post](https://blog.cloudflare.com/enterprise-mcp/)). |
| Detection proxies as defence in depth | MCP-Guard about 89% F1 on its own benchmark ([2508.10991](https://arxiv.org/abs/2508.10991)); scanners that flag 97% of servers are unreliable ([2607.11086](https://arxiv.org/abs/2607.11086)). |
| Usage examples for complex parameters | Anthropic internal: 72% to 90% ([post](https://www.anthropic.com/engineering/advanced-tool-use)). Single vendor measurement. |

## Practitioner consensus, not studied

Tool granularity, output format (JSON vs Markdown vs compact encodings), naming and
namespacing, OAuth scope and consent UX, resources vs tools, versioning of
descriptions, error format A/B, regulated-data servers. Industry sources:
[Anthropic](https://www.anthropic.com/engineering/writing-tools-for-agents),
[Block](https://engineering.block.xyz/blog/blocks-playbook-for-designing-mcp-servers),
[OpenAI Apps SDK](https://developers.openai.com/apps-sdk/plan/tools),
[GitHub MCP server](https://github.com/github/github-mcp-server),
[Cloudflare](https://blog.cloudflare.com/remote-model-context-protocol-servers-mcp/),
[MCP security best practices](https://modelcontextprotocol.io/specification/2026-07-28/basic/security_best_practices),
[OWASP MCP Top 10](https://owasp.org/www-project-mcp-top-10/).

## Where sources disagree

| Topic | Positions | Working answer |
|---|---|---|
| Tool count | Consolidate (Anthropic, Block) vs ~90 fine-grained tools with toolsets (GitHub) vs code mode (Anthropic, Cloudflare) | Few tools per risk tier; code mode for breadth; client tool search for the rest |
| Output format | `structuredContent` + schema (spec, OpenAI) vs Markdown or XML (Block) | Both: structured for programs, compact text for the model; decide by eval |
| Dynamic tool lists | Cut tokens vs break cache and pinning | Stable lists; trim by configuration |
| Injection classifiers | Recommended (Microsoft Prompt Shields, Spotlighting) vs insufficient (Willison) | Defence in depth only; capability separation is the control |
| Server-side tool search | Removed as redundant with host deferral (Sentry) vs company default at the gateway (Uber, Cloudflare) | List directly for one server; search + execute for code mode or aggregation |
| Description length | "By far the most important factor", 3 to 4 sentences minimum (Anthropic docs) vs augmentation regresses 1 in 6 (research) | Every component, tersely; eval decides |
| Examples in descriptions | +18 points on complex parameters (Anthropic) vs may hurt reasoning models (OpenAI) | Eval per target model |
| Per-server OAuth | Spec: every remote server is a resource server vs internal SSO at the gateway (Pinterest, Uber) | Spec for external servers; gateway identity inside a company, with per-tool checks in each server |
| Trifecta scope | Exfiltration only (Willison) vs any state change (Meta Rule of Two) | Count state changes |

## Players with nothing substantive (Nov 2026)

No design guidance found from Netflix, Spotify, Airbnb, LinkedIn, Shopify,
Linear, PayPal, Elastic, Wix, monday.com, Canva, DoorDash, Mercado Libre, Nubank,
iFood, xAI, Mistral or IBM (beyond gateway features). Apple has only confirmed MCP
use in Xcode.
