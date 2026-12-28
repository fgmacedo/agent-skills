# Agent Skills

Practical skills for AI coding agents — focused on performance, architecture, and engineering best practices.

These skills work with [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Cursor](https://cursor.com), [GitHub Copilot](https://github.com/features/copilot), and other AI agents that support the [Agent Skills](https://skills.sh/) format.

## Available Skills

| Skill | Description |
|-------|-------------|
| [python-profiling](skills/python-profiling/) | Structured workflow for profiling and optimizing Python code — CPU hotspots, memory usage, and benchmark-driven validation. |
| [porting-py2-to-py3](skills/porting-py2-to-py3/) | Phased methodology for porting a Python 2.7 codebase to Python 3 while the team keeps shipping: target version, dependency strategy, CI gates, agent loops, staged rollout. |
| [removing-dead-code](skills/removing-dead-code/) | Language-neutral removal of dead code and unused dependencies, ordered by the proof each deletion needs, with production coverage across many services. Python reference included. |
| [python-typing](skills/python-typing/) | Static typing with mypy, pyright, basedpyright and ty: fixing checker errors, making checkers agree, typing dynamic code, suppressions, configuration and typed libraries. |
| [refactoring-python](skills/refactoring-python/) | Safe, incremental refactoring and modernization of Python code: characterization tests first, one named transformation per commit, ports only where a dependency is external, idiomatic Python as the definition of done. |
| [orchestrating-large-changes](skills/orchestrating-large-changes/) | One orchestrating agent delivers a large plan through parallel subagents: risk settled with the user once, after the plan, then an unattended run with rulings, integration, live acceptance in a sandbox and a report. |
| [designing-mcp-servers](skills/designing-mcp-servers/) | Design, review and operate MCP servers: whether to build one, tools from tasks, descriptions, bounded outputs, auth without token passthrough, lethal-trifecta review, evals and observability, with an evidence map from research and industry. |
| [reviewing-code](skills/reviewing-code/) | Write clean code and review diffs or PRs against a base branch using falsifiable correctness, structure, simplicity, and performance invariants, surface-triggered lenses, and parallel review lanes. |

## Installation

### Install all skills

```bash
npx skills add fgmacedo/agent-skills
```

### Install a specific skill

```bash
npx skills add fgmacedo/agent-skills --skill python-profiling
npx skills add fgmacedo/agent-skills --skill porting-py2-to-py3
npx skills add fgmacedo/agent-skills --skill removing-dead-code
npx skills add fgmacedo/agent-skills --skill refactoring-python
npx skills add fgmacedo/agent-skills --skill orchestrating-large-changes
npx skills add fgmacedo/agent-skills --skill designing-mcp-servers
npx skills add fgmacedo/agent-skills --skill reviewing-code
```

### List available skills

```bash
npx skills add fgmacedo/agent-skills --list
```

> See the [skills CLI documentation](https://skills.sh/docs/cli) for more options, including global install (`-g`) and agent targeting (`-a claude-code`).

## Skill Details

### python-profiling

A measurement-driven workflow for making Python code faster and leaner. Guides the agent through:

1. **Understanding the project** — Python version, package manager, existing benchmarks
2. **Establishing a baseline** — pytest-benchmark snapshots or ad-hoc cProfile runs
3. **Identifying bottlenecks** — Decision tree for choosing the right profiling tool (cProfile, line_profiler, py-spy, memray, scalene, tracemalloc)
4. **Optimizing one change at a time** — Common patterns ranked by impact and safety
5. **Deep investigation** — Visual profiling with flamegraphs, memory leak detection

**Trigger phrases:** "make this faster", "profile this code", "reduce memory usage", "find bottlenecks", "this is slow", "optimize performance"

**Tools covered:** cProfile, line_profiler, py-spy, tracemalloc, memray, scalene, snakeviz, pytest-benchmark

### porting-py2-to-py3

A phased workflow for moving a Python 2.7 codebase to Python 3 without a long-lived branch. Guides the agent through:

1. **Safety net**: lockfile of what production really runs, coverage gate, golden tests for hashes, tokens and IDs, a one-day spike on the target interpreter
2. **Parseable first**: the syntax-only `futurize --stage1` fixers, so Python 3 tooling can read the code while it still runs on 2.7
3. **Shrink the surface**: hands off to `removing-dead-code`
4. **Modernize on 2.7**: `six` shims, dependency upgrades to the last py2-compatible versions, `python2 -3 -Werror` runs
5. **Ratchet**: a Python 3 CI job with a known-failures list that only moves forward, and a symptom-to-fix table for bytes/str, views, ordering and pickles
6. **Cutover and cleanup**: two images per commit, per-workload switch, cache namespacing, then `pyupgrade`/ruff `UP`

**Trigger phrases:** "port to Python 3", "Python 2.7", "futurize", "2to3", "six", "unicode_literals", "basestring", "which Python version should we target"

**References included:** catalog of every 2→3 change classified as mechanical or judgment, tooling and pin tables, per-version removal table, case studies (Instagram, Dropbox, Yelp, Mercurial), plus a py2-idiom census script, a compile gate script and an uncovered-risk-lines script that turns a coverage report into the manual review list.

### removing-dead-code

Deletion ordered by the proof it needs. Guides the agent through unused imports, unreachable code, unreferenced modules, routes and jobs with zero production hits, and unused dependencies, with one removal per commit carrying its evidence. The workflow is language-neutral: tool categories, the dynamic-reference checklist and the multi-service production coverage design. Each language gets a `references/<language>.md` with its tools and commands; Python ships today (vulture, pyflakes, ruff, deptry, coverage.py, py-spy, tombstones), other languages follow the same structure.

**Trigger phrases:** "remove dead code", "is this still used", "unused dependencies", "clean up before migration"

### python-typing

Makes an agent fix Python typing problems so that every configured checker (mypy, pyright,
basedpyright, ty) sees precise types at the call sites users write:

1. **Detect** how the project really runs its checkers (config, pre-commit, CI, target Python per checker)
2. **Baseline** diagnostics, then **classify** each error (bug, loose annotation, dynamic pattern, divergence, stub gap, config)
3. **Fix** with a ladder from plain annotations to `TYPE_CHECKING`-only declarations, stubs, a single `cast`, and narrow suppressions
4. **Prove** the result with `assert_type` probes under every checker, and finish with no unused suppressions

References cover per-checker behavior, a verified cross-checker suppression matrix and divergence catalog, recipes for
descriptors, metaclasses, decorators, ParamSpec, generic defaults, `dataclass_transform`, TypedDict and mixins, PEP
version gating, library authoring (`py.typed`, `--verifytypes`) and project setup. Every non-obvious fact is backed by an
executable probe in [`claims/python-typing/`](claims/python-typing/).

**Trigger phrases:** "reveal_type shows Any", "decorator loses the signature", `type: ignore`, `[attr-defined]`,
`reportAttributeAccessIssue`, `unresolved-attribute`, "make mypy strict", "adopt ty"

### refactoring-python

Refactoring as a sequence of reviewable commits. Guides the agent through:

1. **Map the target**: a smell census (long functions, parameter counts, nesting, god modules, I/O reached outside adapters, duplicated bodies) named with Fowler's and Kerievsky's catalog and the review lenses (cohesion, DRY, minimum shared context)
2. **Pin behavior first**: characterization tests of the entry point, including what it mutates, writes and raises; golden masters; an oracle comparison when replacing an algorithm
3. **Plan one transformation per commit**: Beck's tidyings, Fowler's moves, Kerievsky's patterns only with two real variants; a subject with "and" is two commits
4. **Execute the loop**: mechanics from the catalog, suite green at every commit, revert on red, stage by path so tests never ride in a `refactor:` commit
5. **Boundaries where they pay**: a port for I/O and proven variation, a parameter for the clock, nothing for "might vary someday"; the domain module importable with the dependency blocked; a boundary test
6. **Pythonic pass**: dataclasses, enums, pathlib, comprehensions, context managers, each with its "behavior changes when" note and a grep that proves the idiom covers the module
7. **Verify and report**: `check_commits.py` (every commit typed and green, no mixed commits, characterization before the first change), then a PR body that separates structure from behavior

**Trigger phrases:** "refactor this", "modernize", "make it testable", "make it pythonic", "split this module", "this is a god class", "copy-pasted logic", "extract into a service", "hexagonal", "ports and adapters", "characterization test", "tidy first"

**Claims:** the Python facts the skill states (patch targets after a move, dataclass hashability, enum string values, import cycles, set ordering) run as executable probes in [`claims/refactoring-python/`](claims/refactoring-python/).

### orchestrating-large-changes

A method for delivering a change too large for one context, with one agent as orchestrator and integrator. Guides the agent through:

1. **Short prose plan**: a shared core (goal, constraints, review focus, dependency graph) and one short file per task naming the packages it owns and its test stubs; a delegate reads the core, its own file and the API docs of what it consumes
2. **Contracts in code**: a skeleton task commits compiling types, fakes, conformance tests, wire fixtures, registration points and every task's tests as skipped stubs before the fan-out; an API-diff check replaces hand-kept contract deltas; Go idioms in `references/go.md`
3. **Settle risk once, after the plan**: the questions only the user can answer, asked in one message with defaults, written into a handoff with binding rules and a definition of done
4. **Harden the plan**: a flake-free baseline under parallel load, then an adversarial review of the plan and the skeleton before the first delegation
5. **Run the lanes**: a task starts when its files do not overlap a task in flight; implementers unskip their stubs, attack the review focus, measure cost at scale and run a per-package lane check; reviewers adjudicate named concerns from `git diff`; carried findings become skipped tests; merges in batches with one integration gate per batch, at most two heavy runs at once
6. **Rule, do not ask**: `Ruling: what - why - cost if wrong`, one ledger line per state change, appended by `scripts/ledger.py add` in the command that acts; reserved items are skipped and reported, never bypassed
7. **Progress from the ledger**: `scripts/ledger.py` reads the plan's graph and the ledger and prints the terminal board, the wall-time table, the report's Mermaid graph and task table
8. **Rehearse and accept live, final review, cleanup and report**: specs, plans, ledger and report stay in a run directory outside the repository and are never committed; the PR holds code, tests and the user-facing docs the change needs; a sandbox with scripted actors, evidence per item, every ruling, gaps, the user's validation and rollback steps

When the result is pull requests in several repositories and Orca is present, the orchestrator delegates one sub-orchestrator per repository as an Orca supervised worker; each runs the same method on its slice and negotiates changes to cross-repository contracts, kept as code in their owner repository, with the parent through Orca messages. In one repository, plain subagents and agent teams are enough.

Composes with the `superpowers` skills (writing-plans, subagent-driven-development, requesting-code-review, using-git-worktrees, finishing-a-development-branch) and works in a reduced form without them.

**Trigger phrases:** "run this while I'm away", "until Monday", "orchestrate", "delegate to subagents", "agent teams", "parallel lanes", "handoff", "integration branch", "live acceptance"

### designing-mcp-servers

Design, review and operate MCP (Model Context Protocol) servers as interfaces for models, and govern many of them behind a company gateway. Guides the agent through eight decisions:

0. **Whether to build an MCP server at all**: CLI plus skill, plain function tools, code mode or discrete tools
1. **Tools from tasks, not endpoints**: an eval task set first, one risk tier per tool, a measured tool-definition budget
2. **Names, descriptions and schemas**: when to use and when not, return shape, limits, strict schemas, `outputSchema`
3. **Outputs and errors**: pagination, projection, `response_format`, announced truncation, `isError` with a fix
4. **Transport, state and primitives**: stdio vs Streamable HTTP, stateless handles, elicitation and tasks, deprecated primitives
5. **Authorization**: OAuth 2.1 resource server, audience checks, no token passthrough, tenancy
6. **Security review**: a per-tool lethal-trifecta table, untrusted content marking, annotations enforced server-side, OWASP MCP Top 10
7. **Evals, tests and operation**: eval-gated description changes, `tools/list` snapshots, OpenTelemetry MCP conventions, versioning

`references/evidence.md` grades each practice by the research and vendor sources behind it, `references/host-compatibility.md` records what Claude, ChatGPT, Codex, Gemini, Copilot Studio and Grok actually honour, `references/platform-governance.md` covers registries and gateways, and `references/spec-baseline.md` pins the spec revision (2026-07-28).

**Trigger phrases:** "MCP server", "expose our API to Claude", "too many tools", "tool descriptions", "remote MCP", "MCP OAuth", "tool poisoning", "lethal trifecta"

### reviewing-code

Why this exists: telling an agent to "follow SOLID, GRASP, and DRY, and keep it simple" fails in two predictable ways. When simplicity wins, the model optimizes for the smallest local diff (hanging phase-specific metadata on a domain object that already travels past, or adding a boolean flag to merge two look-alike functions). When abstraction wins, it wraps a single pure class in an interface and a factory. Checking a long rubric in one blended pass also causes tunnel vision, where early checks consume the attention budget and later checks get rubber-stamped.

`reviewing-code` compiles abstract principles into a table of falsifiable invariants paired with anti-overengineering guardrails, surface-triggered lenses, and a hunt-vs-judge workflow:

1. **Authoring pre-flight & self-review**: check `<base-ref>` neighbors, state placement, real I/O seams, and setup-vs-per-item work while writing code, then audit `git diff <base-ref>...HEAD` before committing
2. **Inventory & surface router (Lead)**: extract concrete symbols matching each invariant's target and activate surface lenses (trust boundaries, persistence/rollout, or sibling skills) only when the diff touches them
3. **Parallel read-only lanes**: fan out one subagent per active lane from the invariants and surface tables with `NO_FINDINGS` explicitly permitted
4. **Adversarial consolidation (Lead)**: refute candidates against `<base-ref>` and each rule's guardrail, deduplicate by root cause, arbitrate lens conflicts, and emit only evidence-backed findings

`references/rubric.md` holds compact diagnostic predicates and Wrong-vs-Right contrasts in Python, Go, and TypeScript.

**Trigger phrases:** "review this PR", "code review", "review my changes", "self-review", "check against main", "is there a simpler way", "transport bag", "SOLID", "GRASP", "DRY"

## Who This Is For

- **Developers** optimizing Python applications and services
- **Tech leads** establishing performance baselines and practices
- **Engineering managers** seeking structured approaches to performance work

## Contributing

Contributions are welcome. Each skill lives in its own directory under `skills/` and must include a `SKILL.md` file with valid frontmatter. See `AGENTS.md` for the full specification.

## License

[MIT](LICENSE)
