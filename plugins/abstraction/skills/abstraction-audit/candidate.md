# Candidates

Every lens returns what it finds in this format, and `abstraction-checks`
takes it as input. One candidate is one rule: one the team wrote down, or one
the code implies. The caller merges the candidates of all the lenses it ran
into one ledger.

## Fields

| Field | Content |
|---|---|
| Rule | The team's own words, quoted, shortened only with `…`. For a rule nobody wrote down, your sentence, marked *inferred* |
| Source | `file:line` of each source. For an inferred rule, the probe or the files it comes from |
| Scope | The repository, or the directory or package the rule is about. A rule only one package can break becomes a check in that package |
| Lens | Seams, business, security, written rules or quality |
| Shape | One of the [shapes](#shapes) |
| Enforced today by | The script, CI step, lint rule, test, trigger or constraint, or nothing |
| Gap | How that enforcement can miss (see [Gaps](#gaps)), or "none" when it is sound |
| Stakes | What breaking it costs, in the team's words when they gave one: law, money, security, tenant isolation, a broken build |
| Probe | The AQL query exactly as you ran it, its verdict, how many roots it checked against a count of your own, and its findings: how many, and two or three by file and function |
| Exceptions | Code that breaks the rule and looks deliberate, each with what you read and why. These are questions for the team, not violations |
| To confirm | What the user decides before it becomes a check: sources that disagree, an inferred rule, an unclear scope, wording and code that differ on purpose |
| Landing | Your suggestion: a check, and whether today's findings are fixed first, let in through a ratchet or only reported; an agent step gated to a small scope; the report only; or *deferred: needs value flow* when its probe would be a broad value-flow query |

When two sources state the same rule, keep one candidate and list both
sources. When they contradict each other, quote both and say so under *To
confirm*.

## Shapes

| Shape | The rule says | Example |
|---|---|---|
| layering | Code in A never imports or calls code in B | "core never imports from extensions" |
| gateway | Only X may call, import or write Y | "only the adapter talks to Stripe"; "one module writes this table" |
| obligation | Every X calls Y, or every X is wrapped by Y | "every route goes through the auth wrapper" |
| ordering | Y happens before X, or never after it; a claim is settled | "no write after the transaction commits"; "a claimed key is completed or released" |
| tag flow | Data of a kind never reaches a sink | "no logger takes a token" (parameter tags, checkable now); "the tenant id comes only from the session" (value flow, experimental) |
| text | A literal, a name, a format or a style appears or doesn't | "no em dashes"; "never `Math.round(x * 100) / 100`" |
| runtime | A property of data or behaviour while the code runs | "every entry balances"; "locked periods reject writes" |
| function | One named function calls, skips or returns something | "`Prewarm` never records a use"; "`Resolve` validates its input first" |
| idiom | A language's rule for every line or file | "every `Lock` has an `Unlock`"; "no import cycle through the barrel"; "file names are snake_case" |
| judgement | Needs a reader's judgement | "keep the diff to the request" |

**Translate, don't drop.** A text or runtime rule usually has a structural
part a check can hold: its single home, the guard every path must pass, the
order of check and write, the tests on its code. "Never hand-roll the
rounding, call `roundCents`" is a text rule for the linter and a gateway rule
for a check. A function rule is a unit test unless it stands for a rule over a
set: "`Pick` never reads `Inflight`" is a test, while "only the router's `pick`
asks the membership" is a gateway. Record the structural part as a candidate of its own; the rest
stays with the tool that enforces it today.

## Gaps

Name the gap concretely. Text matching misses in predictable ways:

- **Directories.** A CI step that greps `src/lib src/app/api` misses the pages
  next to them.
- **Import forms.** A pattern for `from '…'` misses a dynamic `import('…')`, a
  `require`, a re-export and a relative path.
- **Indirection.** A rule about who calls a function, enforced by checking who
  imports it, misses wrappers, re-exports and callbacks.
- **Baselines.** A guard that compares a count against a baseline can let a
  new violation through when an old one is fixed in the same pull request.
  The written-rules lens lists the kinds of baseline.

## Worth a check

A candidate is worth a check when all three hold:

1. **Its shape is one checks are good at**: layering, gateway, obligation,
   ordering or tag flow.
2. **It has a gap**: nothing enforces it, or its enforcement can miss in a
   way you can name. A check that repeats sound enforcement adds nothing.
3. **Breaking it is costly**: law, money, security, tenant isolation, or a
   broken build or bundle. The team's wording ("hard rule", "never") and the
   incidents its guard scripts describe tell you how costly.

Return the others too, marked *handled* when sound enforcement exists or *not
a check* when the rule is text, runtime, function, idiom or judgement only,
with the test or linter that should hold it, so the ledger is complete.

## Writing them down

First a table of every candidate, highest stakes first, with the columns
*Rule*, *Lens*, *Shape*, *Gap*, *Stakes* and the probe's verdict. Then one
block per candidate worth a check, with every field and the query in a code
block.
