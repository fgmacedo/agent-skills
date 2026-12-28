---
name: reviewing-code
description: >
  Use when reviewing a pull request, branch, or git diff against a base branch,
  running a pre-commit self-review, or shaping types, state, and boundaries
  while writing code. Evaluates concrete symbols in the diff with falsifiable
  correctness, structure, simplicity, and performance checks across parallel
  review lanes. Triggers: "review this PR", "code review", "review my changes",
  "self-review", "check against main", "is there a simpler way", "is this clean",
  "SOLID", "GRASP", "DRY", "cohesion", "performance regression".
license: MIT
---

# Reviewing Code

Test concrete symbols in the diff against `<base-ref>` (usually `main`) using the tables
below. Read `references/rubric.md` only for the sections matching your active lane.

## Invariants

| Lane | Invariant | Target in diff | Check | Do not flag when |
|---|---|---|---|---|
| **Correctness** | **Contracts & boundaries** | Changed signatures, edges, retries | Do `0`/empty vs `None`/`nil`, timezones, ordering, retry idempotency, and return/error shapes preserve every caller on `<base-ref>`? | Internal helper relies on invariants enforced at the module boundary. |
| **Correctness** | **Failure semantics** | `try`/`catch`/`except`, multi-step mutations, resources | Are unexpected errors swallowed into `None`/`false`/`[]`, state mutated before a fallible step, or handles/transactions leaked? | Documented best-effort boundary (telemetry, cache) records the failure and degrades. |
| **Correctness** | **Falsifiable tests** | New or updated tests | If the decisive production line or branch is reverted, does a test fail? Do assertions test behavior at a real seam rather than echoing mocks? | Pure structural tidying is already pinned by characterization tests. |
| **Structure** | **State integrity** | New fields/slots on existing or domain types | Does a method of **this type** read the field, and does it hold across the object's lifetime (not a phase A→B transport bag)? | Intrinsic entity state, even when read directly by callers. |
| **Structure** | **Colocation** | Mixed-layer functions; case lists across files | Does one function mix I/O, parsing, and pure policy, or does one new variant edit the same case list in >1 place on `<base-ref>`? | Single-caller helpers that change together live in one file. |
| **Structure** | **Knowledge DRY** | Duplicated blocks; shared helpers with flags | Do two blocks encode the **same business decision**? Conversely, did an extraction merge independent policies behind a boolean/mode flag? | Look-alike blocks evolve for different reasons. |
| **Structure** | **Real seams & minimum context** | Wide params, `a.b.c` chains, new interfaces/ABCs | Does each function take only the values it reads? Does every new interface wrap **external I/O** or have **≥2 runtime implementations today**? | Port wraps external I/O with 1 production adapter so domain tests run offline. |
| **Structure** | **Subtractive simplicity** | New classes, hierarchies, flags, branch ladders | Name the problem first (known algorithm, data structure, protocol, stdlib primitive): can plain data + a pure function solve it with fewer moving parts? | Compression hides domain names, hurts debuggability, or turns into code golf. |
| **Structure** | **Base symmetry** | New helpers, error types, retries, API shapes | Does `<base-ref>` already have a house helper or sibling convention this diff bypassed or contradicted? | Diff deliberately replaces or isolates a broken legacy pattern. |
| **Performance** | **Performance delta** | Loops, I/O calls, setup/compile, collections | Against `<base-ref>` at size $N$: worse asymptotic cost ($O(N^2)$), N+1 I/O, per-call/per-instance setup that belongs at init, or unbounded stream materialization? | Complexity, I/O count, setup frequency, and memory bounds match `<base-ref>` outside hot paths. |

## Surface-Triggered Lenses

Activate **only** when the diff touches the surface:

| Surface in diff | Check or skill to compose |
|---|---|
| **Trust boundary:** external inputs, auth, SQL/shell/URLs, logs, CI/deps | Server-side authz per resource/tenant (*fail-closed*), parameterized queries/commands, SSRF/path bounds, no secrets/PII in logs or errors, pinned CI actions/lockfiles. Load project AppSec policy/skill if present. |
| **Persistence & rollout:** migrations, wire schemas, caches, queues, locks | *Expand/contract* compatibility across mixed old/new replicas, table-lock/rewrite risk, safe deserialization of in-flight payloads. |
| **Hot path** with strict latency/memory budget | Compose with `python-profiling` (or language profiler) before micro-optimizing beyond asymptotic and I/O checks. |
| **MCP** servers, tools, prompts | Compose with `designing-mcp-servers`. |
| **UI** components, HTML/CSS | Compose with `web-design-guidelines`, `a11y-debugging`, or `flutter_a11y_agent`. |
| **Deletion** of modules, routes, jobs, packages | Compose with `removing-dead-code`. |

## Authoring (when writing code)

1. Before adding helpers, fields, or abstractions, read 1–2 sibling files on `<base-ref>` and verify the planned shape satisfies **Invariants** and any active row in **Surface-Triggered Lenses**.
2. Before committing, run **Review** below on `git diff <base-ref>...HEAD`, fix `Critical` and `Important` findings, delete reasoning-dump comments, and revert each new test's guarded line once to confirm it fails.

## Review (when auditing a diff or PR)

1. **Build the diff inventory (Lead):** Run `git diff --stat <base-ref>...HEAD` and `git diff <base-ref>...HEAD`. Read full modified functions, `git grep -n '<symbol>' <base-ref>` for callers of changed signatures, and 1–2 sibling modules. Extract the symbols matching each `Target in diff` and any touched `Surface in diff`.
2. **Execute lanes:** Group active checks by `Lane` in **Invariants**, plus one lane per triggered row in **Surface-Triggered Lenses** (skip any lane with zero targets in the diff). When subagents are available and the diff exceeds ~80 lines, >2 files, or triggers a surface lens, dispatch active lanes to parallel read-only subagents; otherwise run them as separate sequential passes. Each lane checks **only** its assigned rows and matching sections in `references/rubric.md`, drops items matching `Do not flag when`, treats `NO_FINDINGS` as a valid return, and reports `[Invariant] path:start-end`, the concrete `<base-ref>` scenario, and the exact fix.
3. **Verify & arbitrate (Lead):** Open every cited `path:line` and `<base-ref>` caller. Drop misreads and guardrail-excused items. Merge findings sharing a root cause into the single simplest fix. Resolve conflicts in lane order: `Surface & Correctness` > `Structure` > `Performance`.
4. **Emit findings:** Drop linter trivia, hypothetical future requirements, unmeasured micro-optimizations, and vague advice.
   - `Critical`: broken behavior or `<base-ref>` caller contract, security or rollout hazard, swallowed error or partial state corruption, or severe asymptotic/N+1 regression at production scale.
   - `Important`: structural, symmetry, or test-proof violation from the tables above that compounds coupling, hides bugs, or misses a demonstrably simpler design.
   - `Minor`: local clarity or boundary tightening worth fixing in this diff.

   Format each finding:
   ```markdown
   - **[Severity] [Invariant] `path/to/file.ext:start-end`: Short title**
     - **Why:** Concrete input, `<base-ref>` caller, scale $N$, or coupling scenario.
     - **Fix:** Exact move (what moves, extracts, or gets deleted).
   ```
   End with `APPROVE` | `APPROVE WITH MINORS` | `REQUEST CHANGES` and 1–2 sentences comparing the diff to `<base-ref>`. Emit zero padded suggestions when clean.
