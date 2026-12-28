# Rubric Predicates and Examples

Sections match the `Invariant` names in `SKILL.md`.

## Contracts & boundaries

- Truthiness checks (`if not x`, `x || def`) must not treat valid zero-values (`0`, `""`, `false`) as missing (`None`, `undefined`, `nil`).
- Return shapes, mutations, and raised errors must satisfy every caller on `<base-ref>` (`git grep -n -w '<symbol>' <base-ref>`).
- Outputs must not depend on unordered map/set iteration, naive timestamps, or float money math.
- Retried or concurrent executions must be idempotent.

**Wrong (Python):** returns `None` where `<base-ref>` callers iterate, and drops `0` cent overrides.
```python
def matching_discounts(items: list[LineItem], override_cents: int | None = None) -> list[int] | None:
    if not items:
        return None
    if override_cents:
        return [override_cents for _ in items]
    return [item.default_discount_cents for item in items]
```
**Right:**
```python
def matching_discounts(items: list[LineItem], override_cents: int | None = None) -> list[int]:
    if not items:
        return []
    if override_cents is not None:
        return [override_cents for _ in items]
    return [item.default_discount_cents for item in items]
```

## Failure semantics

- Never collapse unexpected exceptions (DB outage, bug, permission error) into domain `False`/`None`/`[]`.
- Mutate in-memory state only after fallible I/O or validation succeeds, and release handles/transactions on every path.

**Wrong (Python):** mutates `self.allocated` before `repo.reserve` and swallows DB errors as `False`.
```python
def try_allocate(self, repo: QuotaRepo, count: int) -> bool:
    if self.allocated + count > self.limit:
        return False
    self.allocated += count
    try:
        repo.reserve(count)
        return True
    except Exception:
        return False
```
**Right:**
```python
def try_allocate(self, repo: QuotaRepo, count: int) -> bool:
    if self.allocated + count > self.limit:
        return False
    try:
        repo.reserve(count)
    except QuotaConflictError:
        return False
    self.allocated += count
    return True
```

## Falsifiable tests

- Reverting the decisive branch, formula, or guard in the production diff must fail at least one test.
- Assert observable outputs and state transitions using real values or recording fakes at I/O ports, not mock-call echoes on internal helpers.

**Wrong (TypeScript):** passes even when `applyCoupon` computes a negative total.
```ts
const calc = vi.spyOn(pricing, "computeDiscount").mockReturnValue(500);
await applyCoupon(mockRepo, sampleOrder, "SAVE5");
expect(calc).toHaveBeenCalledWith(sampleOrder, "SAVE5");
```
**Right:**
```ts
const fakeRepo = new FakeOrderRepo([makeOrder({ id: "ord-1", subtotalCents: 300 })]);
const updated = await applyCoupon(fakeRepo, "ord-1", makeCoupon({ percentOff: 100, maxDiscountCents: 500 }));
expect(updated.totalCents).toBe(0);
```

## State integrity

- At least one method or invariant of the type itself must read every new field.
- Fields that are `None`/`nil`/`undefined` outside one pipeline phase or piggyback on an entity only because it travels from phase A to phase B do not belong on the type.
- Fix via **Split Phase** (return a phase envelope) or a **side table** owned by the producer/consumer layer (keyed by identity / `WeakMap` when equality is value-based).

**Wrong (Python):** loader parks `_source_line` and `_compiled` on domain value `Rule`.
```python
@dataclass
class Rule:
    code: str
    expression: str
    _source_line: int | None = None
    _compiled: re.Pattern[str] | None = None
```
**Right:**
```python
@dataclass(frozen=True)
class Rule:
    code: str
    expression: str

@dataclass(frozen=True)
class LoadedRuleSet:
    rules: tuple[Rule, ...]
    compiled_by_code: dict[str, re.Pattern[str]]
    line_by_code: dict[str, int]
```

**Wrong (TypeScript):** CSV import transient fields added to `Invoice`.
```ts
export interface Invoice {
  id: string;
  totalCents: number;
  csvRowNumber?: number;
}
```
**Right:**
```ts
export interface Invoice { id: string; totalCents: number; }
export interface ImportedInvoiceRow { rowNumber: number; invoice: Invoice; }
```

## Colocation

- **Divergent change:** split functions that interleave HTTP/CLI parsing, DB/network I/O, and pure domain policy (*Pure Core, Imperative Shell*).
- **Shotgun surgery:** if adding one enum/tier/status variant edits switches in >1 file on `<base-ref>`, consolidate into one exhaustive table, enum method, or registry.
- **Anti-sprawl:** keep single-caller helpers that change together in the same module.

**Wrong (Go):** handler mixes JSON decode, SQL query, and tier grace-day rules duplicated elsewhere.
```go
func HandleRenewal(w http.ResponseWriter, r *http.Request, db *sql.DB) {
	var req RenewalRequest
	_ = json.NewDecoder(r.Body).Decode(&req)
	var tier string
	var dueAt time.Time
	_ = db.QueryRowContext(r.Context(), "SELECT tier, due_at FROM subs WHERE id = $1", req.SubID).Scan(&tier, &dueAt)
	grace := 3
	if tier == "enterprise" { grace = 30 } else if tier == "pro" { grace = 10 }
	_ = json.NewEncoder(w).Encode(map[string]bool{"expired": time.Now().After(dueAt.AddDate(0, 0, grace))})
}
```
**Right:**
```go
var graceDaysByTier = map[Tier]int{TierFree: 3, TierPro: 10, TierEnterprise: 30}

func IsPastGrace(tier Tier, dueAt, now time.Time) bool {
	days, ok := graceDaysByTier[tier]
	if !ok { days = graceDaysByTier[TierFree] }
	return now.After(dueAt.AddDate(0, 0, days))
}
```

## Knowledge DRY

- Extract when two places encode the **same business decision** (changing rule A forces changing rule B).
- Keep separate when two blocks merely look alike today. Never merge independent policies with a boolean or mode flag (`forTax = false`, `strict = True`).

**Wrong (TypeScript):** storefront rounding coupled to tax-filing rules via `forTaxFiling`.
```ts
export function summarizeLines(lines: Line[], forTaxFiling = false): number {
  const billable = lines.filter((l) => (forTaxFiling ? !l.isGiftCard : l.amountCents > 0));
  const raw = billable.reduce((acc, l) => acc + l.amountCents, 0);
  return forTaxFiling ? Math.trunc(raw * 0.92) : Math.round(raw);
}
```
**Right:**
```ts
export function checkoutSubtotalCents(lines: readonly Line[]): number {
  return lines.filter((l) => l.amountCents > 0).reduce((s, l) => s + Math.round(l.amountCents), 0);
}

export function taxableBaseCents(lines: readonly Line[]): number {
  const eligible = lines.filter((l) => !l.isGiftCard).reduce((s, l) => s + l.amountCents, 0);
  return Math.trunc(eligible * TAXABLE_RATIO);
}
```

## Real seams & minimum context

- Pass the 1–2 values a function reads, never `Request`, `Session`, `AppConfig`, or deep `a.b.c.d` chains.
- Keep interfaces/ports only for **external I/O** or **≥2 runtime implementations today**. Collapse 1-implementation pure ABCs, factories, and `Clock` wrappers into direct calls or value/function parameters.

**Wrong (Python):**
```python
class ClockProvider(ABC):
    @abstractmethod
    def utc_now(self) -> datetime: ...

def is_token_fresh(request: Request, config: AppConfig, clock: ClockProvider) -> bool:
    issued_at = datetime.fromisoformat(request.headers["X-Issued-At"])
    return (clock.utc_now() - issued_at) <= timedelta(seconds=config.auth.max_token_age_sec)
```
**Right:**
```python
def is_token_fresh(issued_at: datetime, *, now: datetime, max_age: timedelta) -> bool:
    return (now - issued_at) <= max_age
```

## Subtractive simplicity

- Name the underlying problem first (standard algorithm, data structure, protocol, stdlib primitive).
- Replace static strategy hierarchies, single-method classes, and branch ladders with declarative data + one pure function.
- Compute derived values from source fields instead of maintaining synchronized mutable fields.

**Wrong (Python):** ABC + subclasses + factory for static backoff numbers.
```python
class BackoffPolicy(ABC):
    @abstractmethod
    def delay_ms(self, attempt: int) -> int: ...

class FastBackoff(BackoffPolicy):
    def delay_ms(self, attempt: int) -> int: return min(100 * (2 ** attempt), 1_000)

class StandardBackoff(BackoffPolicy):
    def delay_ms(self, attempt: int) -> int: return min(500 * (2 ** attempt), 10_000)
```
**Right:**
```python
BACKOFF_BOUNDS_MS: dict[str, tuple[int, int]] = {"fast": (100, 1_000), "standard": (500, 10_000)}

def backoff_delay_ms(kind: str, attempt: int) -> int:
    base_ms, cap_ms = BACKOFF_BOUNDS_MS[kind]
    return min(base_ms * (2 ** attempt), cap_ms)
```

## Base symmetry

- Check sibling modules on `<base-ref>` before introducing custom HTTP/retry wrappers, error shapes, config lookups, or naming conventions.

**Wrong (TypeScript):** raw `fetch` + `{ ok, error }` envelope beside a codebase using `ApiClient`.
```ts
export async function loadSeatQuota(orgId: string): Promise<{ ok: boolean; seats?: number }> {
  const res = await fetch(`${process.env.BILLING_URL}/orgs/${orgId}/quota`);
  return res.ok ? { ok: true, seats: ((await res.json()) as { seats: number }).seats } : { ok: false };
}
```
**Right:**
```ts
export async function getSeatQuota(client: ApiClient, orgId: string): Promise<number> {
  return (await client.getJson<{ seats: number }>(`/orgs/${encodeURIComponent(orgId)}/quota`)).seats;
}
```

## Performance delta

- **Asymptotic:** nested linear scans (`in list`, `Array.find`, slice scan inside loop) turning $O(N)$ into $O(N \times M)$.
- **I/O cardinality:** N+1 queries/RPCs or per-call client creation inside loops.
- **Setup placement:** regex/schema/template compilation or static indexing repeated per call or per domain instance instead of module/init/batch setup.
- **Memory:** streams materialized into full lists, unbounded caches, or `@lru_cache` on instance methods retaining `self`.

**Wrong (Go):** per-item regex compile, $O(N \times M)$ slice scan, and N+1 SQL query.
```go
for _, u := range users {
	if !regexp.MustCompile(`^[^@]+@[^@]+\.[^@]+$`).MatchString(u.Email) { continue }
	if slices.Contains(blockedIDs, u.ID) { continue }
	var active bool
	_ = db.QueryRowContext(ctx, "SELECT active FROM accounts WHERE user_id = $1", u.ID).Scan(&active)
	if active { out = append(out, u.Email) }
}
```
**Right:** hoist `var emailRe = regexp.MustCompile(...)` to package scope, index `blockedIDs` into `map[string]struct{}` once, and query `store.ActiveUserIDs(ctx, candidateIDs)` in one batch.
