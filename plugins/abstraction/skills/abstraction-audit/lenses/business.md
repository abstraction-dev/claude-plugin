# Business invariants

Business rules are where defects cost the most: a total that doesn't balance,
a status set without its check, a rule computed in two places that drift
apart. A check can't verify the values, but it can hold the structure that
keeps them right: who may change each piece of state, what every path that
changes it must pass, in which order, and whether the code is tested. Run
queries through `run_check` as unsaved checks, and load `abstraction-aql`
before writing one.

## 1. Find the business core

Look for where money, state and law live:

- **Domain docs**: a glossary, a domain model, docs per business area, project
  skills that hold domain rules.
- **Regulation and policy citations** in code comments: a law, a standard, a
  contract clause. A function that cites one implements a rule someone can be
  held to.
- **Rule registers**: a directory of one file per rule, a "single definition"
  list, a table of statuses and their transitions.
- **The code that changes state**: status enums and the functions that set
  them, calculators (prices, taxes, balances, fees), the writers of the core
  tables (`DatabaseWriter` role), and validation schemas at the edges.
- **Database constraints and triggers**: each states a business invariant
  the code must respect.
- **Tests with an answer key**: simulation or end-to-end suites that judge
  business output against known results.

Name the three to five areas where a mistake costs the most, and work on
those only.

## 2. Turn each invariant into structure

| Invariant shape | Check | Example |
|---|---|---|
| **Single writer**: one place changes this state | Gateway: only the home calls the writer | `assertSubset(writer.callers().setTestVisibility(TestVisibility.Exclude), home)` |
| **Guarded change**: every path that changes it passes the guard | Obligation over the change's entry points | `duringCallsTo(postingEntryPoints).assertCalls(validateBalance)` |
| **Order**: nothing writes after the transaction committed; a claimed key is settled | Ordering ([below](#3-ordering-rules)) | `afterCallTo(commit).assertNeverCalls(writes)` |
| **One definition**: a rule is computed in one place | No structural copies of the home (see the [quality lens](quality.md)) and callers use it | `assertEmpty(home.structurallySimilar(0.8).setTestVisibility(TestVisibility.Exclude))` |
| **Constants in one place**: rates, account numbers, thresholds | Variables holding the literal live only in the home | `variables().filterValue("^10000$")` outside the home, for a payout limit. Literals written inline in an expression aren't visible; leave those to a linter. |
| **Tested**: the business core is exercised by tests | Exported functions of the core are called by a test, and changed ones keep that | See below |

A runtime invariant ("every entry balances") becomes its guard ("every
posting path calls the balance check") and its home ("only the engine writes
entries"). Say in the check's comment which runtime mechanism (constraint,
trigger, test) holds the value itself.

**Probe before you propose.** An obligation over the real entry points often
finds paths that skip the guard on purpose: committing an already validated
draft, reversing a balanced entry. These are requirements to confirm with the
author, not violations.

## 3. Ordering rules

Return at least one ordering candidate from the business core when its code
has one of these shapes. Teams rarely write them down, and no grep can hold
them.

**Where they hide:**

- **Pairs that must close**: claim and settle (an idempotency key, a lock, a
  lease, a reservation), open and commit or roll back, begin and end.
- **Done is final**: after a commit, a filing or a send, no further write to
  the same thing, and no second claim.
- **Check, then act**: validate before the write, verify a signature before
  parsing the body, record the audit entry with the change.
- **Act, then announce**: emit the event or send the notification only after
  the write succeeded.

Read the function that opens the pair before writing the query: the order
the code follows is the requirement, and its comments often say why.

**Which forms hold:**

| Rule | Query | Reliable? |
|---|---|---|
| After X, never Y | `afterCallTo(x).assertNeverCalls(y)` | Yes |
| After X, never Y until Z | `afterCallTo(x).untilCallTo(z).assertNeverCalls(y)` | Yes |
| After X, always Y | `afterCallTo(x).assertCalls(y)` | Only without early returns; see below |
| Whoever does X also does Y, order aside | `duringCallsTo(x.callers()).assertCalls(y)` | Yes; weaker |

**After X, always Y needs Y on every path after X**, including an early
`return` that leaves before Y is due. The common idiom is the guard right
after the claim: `if ('response' in claimed) return claimed.response`, where
nothing was claimed and nothing needs settling. When the strict form fails
on every activation, test the reach: run
`afterCallTo(x).assertNeverCalls(y)` with the same operands. If that fails on
the same activations, Y is reached after X, and the failure is the early
exit. Read it; when the early path holds nothing to settle, fall back to the
order-free form and say in the check's comment that it holds the pairing,
not the order: a new early return after X that skips Y still passes.

**Prove it can fail** by flipping the assertion over the same operands:
`assertCalls` to `assertNeverCalls`, or the reverse. One of the two must fail
naming the activations you expect.

## 4. Measure how well the core is tested

```typescript
let core = files().filterName("src/billing/**").parentModules().functions(Is.Exported).setTestVisibility(TestVisibility.Exclude)
let calledByTests = core.callers().setTestVisibility(TestVisibility.Only).callees().setTestVisibility(TestVisibility.Exclude)
assertEmpty(core.filterNotIn(calledByTests))
```

- Reset the test visibility after `callees()`; otherwise the fan-out keeps
  only test code and every function looks untested.
- This counts direct calls from tests. A function tested only through its
  callers counts as untested; say so when you report the number.
- Propose the diff-review form, which holds the line without asking for a
  backfill: changed exported functions in the core are called by a test.
  Main has no diff, so validate the operands without `filterChanged()` and say
  the first real test is a pull request.

## 5. Domain review, the agent step that can earn its cost

For the one or two modules where a wrong change does the most harm (tax,
pricing, ledger, payouts), an agent step can review each change against the
team's own domain docs or skills. Gate it with `filters.paths` to that
module, so it runs only on the pull requests that touch it, and use a smaller
model at low effort unless the domain needs more. Write its message as a
reviewer's brief: the docs to judge against, what to flag (a changed rule
without a cited source, a calculation that no longer matches the docs), and
what not to flag. Never run it during an audit; its first real test is a
pull request.

## What to return

The core areas you chose and why. Then each invariant as a candidate
([candidate.md](../candidate.md)): the paths that skip the guard go under
*Exceptions*, with why they might be deliberate. Add the test coverage of
each core area, and the domain review step if one is worth its cost.
