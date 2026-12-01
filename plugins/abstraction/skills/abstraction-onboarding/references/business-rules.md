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
| **Order**: nothing writes after the transaction committed, or between the open and the check | Ordering | `afterCallTo(ownTransaction).exempt(…).assertNeverCalls(writes)` |
| **One definition**: a rule is computed in one place | No structural copies of the home (see the duplication reference) and callers use it | `assertEmpty(home.structurallySimilar(0.8).setTestVisibility(TestVisibility.Exclude))` |
| **Constants in one place**: rates, account numbers, thresholds | Variables holding the literal live only in the home | `variables().filterValue("^19[0-9]{2}$")` outside the home. Literals written inline in an expression aren't visible; leave those to a linter. |
| **Tested**: the business core is exercised by tests | Exported functions of the core are called by a test, and changed ones keep that | See below |

A runtime invariant ("every entry balances") becomes its guard ("every
posting path calls the balance check") and its home ("only the engine writes
entries"). Say in the check's comment which runtime mechanism (constraint,
trigger, test) holds the value itself.

**Probe before you propose.** An obligation over the real entry points often
finds paths that skip the guard on purpose: committing an already validated
draft, reversing a balanced entry. These are requirements to confirm with the
author, not violations.

## 3. Measure how well the core is tested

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

## 4. Domain review, the agent step that can earn its cost

For the one or two modules where a wrong change does the most harm (tax,
pricing, ledger, payouts), an agent step can review each change against the
team's own domain docs or skills. Gate it with `filters.paths` to that
module, so it runs only on the pull requests that touch it, and use a smaller
model at low effort unless the domain needs more. Write its message as a
reviewer's brief: the docs to judge against, what to flag (a changed rule
without a cited source, a calculation that no longer matches the docs), and
what not to flag. Never run it during onboarding; its first real test is a
pull request.

## What to return

For each proposal: the invariant in the team's words and where it comes from,
the check's shape and query exactly as you ran it, its verdict and findings,
the paths that skip the guard and why they might be deliberate, and how it
should land. Add the test coverage of each core area, and the domain review
step if one is worth its cost.
