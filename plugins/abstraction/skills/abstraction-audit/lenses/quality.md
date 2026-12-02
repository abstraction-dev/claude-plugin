# Duplication and doc comments

Most teams care whether code is copied and whether its public functions are
documented, but few write either down as a rule. Measure both on the
workspace's main branch, then propose a check only where the code shows the
team already holds the line. Run every query through `run_check` as an
unsaved check, and load the `abstraction-aql` skill before writing one.

`assertEmpty(x)` fails with the count in its summary, which makes it the
counting probe. A failing `assert(…)` reports no numbers. Results can be large;
when one goes to a file, read the summary and a sample with a script.

## Duplication

`structurallySimilar(threshold)` finds functions with the same body shape as
the receiver: locals may be renamed, statements compare as a set, callees as a
set of names. The threshold bands: 1 is the same statements; 0.8 to 1 a copy
with an edit or two; 0.6 to 0.8 a twin with several edits, or a family that
shares most of its calls. Very small functions (a few lines) are below the
size floor and never match; guard those by name instead. If the method isn't
available in the workspace, say so and skip this part.

1. **Measure by area.** For each main package or top-level source directory,
   with tests excluded, run
   `assertEmpty(area.structurallySimilar(0.9))`. A receiver of several
   functions keeps the 10 best matches per function, so keep areas small
   enough to read.
2. **Classify each cluster by reading the code:**
   - **a copied business rule** (a calculation, a status, a date rule): the
     costly kind, because the copies drift apart;
   - **a helper written again** where a shared one already exists;
   - **boilerplate the framework asks for** (route handler skeletons, test
     setup, generated code): ignore;
   - **a deliberate family** (one adapter per provider, one printer per
     language): ignore.
3. **Propose checks only for the costly kinds:**
   - **No new copies of a canonical function.** For a function the team
     treats as the one definition of a rule:
     ```typescript
     let canon = functions().filterInFileWithName("src/money/round.ts").filterNameExact("roundCents")
     assertNotEmpty(canon)
     // roundCents is the one definition of cent rounding; a copy drifts.
     assertEmpty(canon.structurallySimilar(0.8).setTestVisibility(TestVisibility.Exclude))
     ```
     Today's copies go in a ratchet (`filterNotIn` by name) or in a fix.
   - **Changed code doesn't copy existing code.** A diff-review rule at
     `warning`:
     ```typescript
     let changed = functions().filterChanged().setTestVisibility(TestVisibility.Exclude)
     // A changed function that copies another should call it instead.
     assertEmpty(changed.structurallySimilar(0.9).filterNotIn(changed))
     ```
     Main has no diff, so `run_check` passes it without checking anything.
     Validate the same query without `filterChanged()` on one area, and say
     that its first real test is a pull request.
   - Never put a threshold below 0.8 in a check: families flood it.
4. **Existing copies of a business rule** are quick-fix candidates
   (`abstraction-checks` → *Deciding how it lands*): merging two copies into
   one call is often a small change. Name both locations.

## Doc comments

1. **Measure coverage by area.** Count exported functions and the
   undocumented ones, tests excluded:
   ```typescript
   let exported = files().filterName("src/billing/**").parentModules().functions(Is.Exported).setTestVisibility(TestVisibility.Exclude)
   assertEmpty(exported.filterNotIn(exported.filterHasDocComment()))
   ```
   Count members through `modules()` or `files().parentModules()`. The root
   `functions(Is.Exported)` also counts lambdas nested in exported functions.
   Spot-check a few rows before trusting a number. Do the same for
   `types(Is.Exported)`.
2. **Read what the team says about comments** in the rule list. Never propose a
   doc check against a stated convention such as "no comments unless needed".
3. **Propose by coverage:**

   | Coverage of an area | Proposal |
   |---|---|
   | 90% or more | Changed exported functions keep a doc comment: `assertSubset(exported.filterChanged(), exported.filterHasDocComment())`, diff review, `warning` or `fail` |
   | 50% to 90% | A coverage floor set to today's coverage, rounded down, at `warning`, so it can only rise (the built-in *Doc comments* suggestion has one to adapt) |
   | Below 50%, no stated convention | No check. Report the number |

   Public surfaces matter most: published packages, SDKs and HTTP handlers.
4. **Doc-comment drift** (the built-in agent step that compares a changed doc
   comment with its code) costs a model run per pull request. Propose it only
   for a public surface, gated by `filter_paths`.

## What to return

Each proposal as a candidate ([candidate.md](../candidate.md)), with the
numbers behind it, its severity and `runs_on`, and why the team would want
it. Then the areas you measured and the ones where you proposed nothing, with
their numbers.
