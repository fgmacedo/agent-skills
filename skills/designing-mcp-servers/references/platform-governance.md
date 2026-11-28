# Running many MCP servers: gateway, registry, governance

For a platform team that lets many teams publish MCP servers to many agents. The
pattern that companies converged on in 2026 (Uber, Pinterest, Cloudflare, Amazon,
Docker, Kong at MCP Dev Summit NA,
[InfoQ](https://infoq.com/news/2026/04/aaif-mcp-summit)):

```text
 agents / hosts
      |
      v
 +-----------+   policy, authz, rate limit, DLP, audit, code mode
 |  gateway  |---------------------------------------------+
 +-----------+                                             |
      |  only registered, enabled tools                    |
      v                                                    v
 +-----------+  owner, review status, description diffs  +---------+
 | registry  |<------------------------------------------| servers |
 +-----------+                                           +---------+
```

## Registry (control plane)

- Only servers in the registry are approved for production. Registration needs
  security, privacy and AI review
  ([Pinterest](https://medium.com/pinterest-engineering/building-an-mcp-ecosystem-at-pinterest-d881eb4c16f1)).
- "Discovery doesn't imply exposure": every discovered server and tool starts
  disabled until its owner enables it
  ([Uber](https://www.uber.com/bl/en/blog/designing-mcp-gateway/)).
- Every description change is a diff the server owner approves, with rollback.
  Generated descriptions (Uber drafts them with an LLM from Protobuf/Thrift
  definitions) go through the same approval.
- Each server has an owner, a staging and production entry, and a smoke test.
- A public registry listing is not vetting: the official MCP registry does not
  remove servers for vulnerabilities
  ([moderation policy](https://modelcontextprotocol.io/registry/moderation-policy.md)).
  Vet internally.
- Hosts can be restricted to the internal registry (GitHub Copilot "registry only";
  a managed-settings allowlist is the stronger control,
  [docs](https://docs.github.com/en/copilot/how-tos/administer-copilot/manage-mcp-usage/restrict-based-on-registry)).

## Gateway (data plane)

- Authentication once at the edge (SSO or OAuth), coarse policy there, and
  per-tool authorization in the server (Pinterest: Envoy validates the JWT, a
  decorator authorizes each tool). Mesh identity only for low-risk reads.
- Per-portal or per-group tool policy: the same server exposes read-only tools to
  one group and writes to another
  ([Cloudflare](https://blog.cloudflare.com/enterprise-mcp/)).
- DLP on requests and responses: redact personal data and internal identifiers
  before they reach external models; block personal data from specific servers.
- Rate limits and token budgets per user and per team.
- **Cross-server Rule of Two.** No team sees which servers sit beside its own,
  so the gateway owns combinations: one team's untrusted-content reader plus
  another team's "post to Slack" in the same agent configuration. Review agent
  configurations and toolsets, not only servers.
- Response projection at the gateway (the model names the fields it wants).
- Code mode at the gateway collapses many servers into search + execute: 52 tools
  at 9,400 tokens became 2 tools at about 600, flat as servers are added
  (Cloudflare). Admins choose off, opt-in, default or enforced.
- Shadow-server detection: DLP rules matching JSON-RPC bodies (`initialize`,
  `tools/list`, `protocolVersion`) on egress.
- Long-running calls through an async submit/poll facility at the gateway.
- Third-party servers that need the user's own credential: relay through the
  gateway with token exchange at the third party, and document the exception to
  "no passthrough" explicitly.

## Server template

New servers start from a template with: default-deny writes, audit logging,
OTel, CI with conformance and a `tools/list` snapshot, secrets from the secret
manager, deployment manifests. Remote by default; local servers are a liability
for a company fleet.

Templates and their docs drift (a scaffold still documenting `/sse` while the code
serves `/mcp`); test the template itself in CI.

## Per-server access grants

Make servers and tools securable objects in the existing permission system:
visibility of a server separate from permission to call each tool (Snowflake,
Databricks Unity Catalog). Cap recursion depth of agent-calls-tool-calls-agent
(Snowflake: 10).

## Adoption

- A discovery page listing hundreds of tools gets low adoption; bundling tools into
  ready agent configurations (with skills and procedures) is what teams use.
- The protocol is the easy part. Identity, review and ownership are the work.
