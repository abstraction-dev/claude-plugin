---
name: abstraction-onboarding
description: First session with Abstraction on a repository. Find the checks that pay off where Abstraction is strongest — the team's wrappers around SDKs and capabilities, its business invariants, its security mechanisms, and the written rules its current tooling can miss — validate them against main, agree with the author how each one lands, and propose them as a check file. Use when someone has just connected a repository, asks what Abstraction can do for their codebase or which checks they should have, or wants the rules in their CLAUDE.md, AGENTS.md or contributing guide enforced on every pull request.
---

# Abstraction onboarding

A team that connects a repository already has rules, written down or built
into how the code is shaped. Onboarding finds the ones Abstraction enforces
better than anything the team has now, proves each against the code, and
proposes a first check file. It doesn't invent rules, and it doesn't spend
effort where a linter or a test is the better tool.

By the end of the session, the team should have:

1. **One finding their current tooling misses**, confirmed by reading the
   code. This comes first in the report, because it shows what the rest is
   worth.
2. **Three to five validated checks** in one check file, drawn from the
   lenses below, each with a small diagram of what it enforces, proposed as a
   pull request.
3. **A plan for each rule that has violations today**: fixed now, let in
   through a ratchet, or only reported, chosen with the author.
4. **A rule ledger**: the rules found, where each is enforced today, and the
   gap.

This skill decides what to build. To build each check, follow the
`abstraction-checks` skill, and load `abstraction-aql` before writing a query.

## What checks are good at

| Strong: lead with these | Weak: leave them to other tools |
|---|---|
| Who may call or import what: gateways, layering | Text and literals inside expressions: a linter |
| What every path must pass: `duringCallsTo` obligations | Runtime values, such as totals that must balance: tests and database constraints |
| Order within a flow: `afterCallTo(…).untilCallTo(…)` | Vulnerable dependencies: a dependency scanner |
| Sensitive data reaching a sink: entity tags | Formatting and naming inside a file: a linter or formatter |

A rule that mixes both keeps its structural part as a check and leaves the
rest where it is. "Money rounds with `roundCents`, never by hand" is a text
rule for the linter, and a gateway rule for a check: amounts reach the ledger
only through the functions that call `roundCents`.

## The lenses

Look through these lenses, in this order of value:

| Lens | What it finds | Who does it |
|---|---|---|
| **Seams** | The team's wrapper around an SDK or capability (logging, config, HTTP, database, processes, files, LLMs, payments), and the code that goes around it | You, in one cheap AQL pass: [references/seams.md](references/seams.md) |
| **Business invariants** | The single writer of each piece of state, the guard on every path that changes it, the order of check and write, transactions, tests on the business core | `domain-mapper`: [references/business-rules.md](references/business-rules.md) |
| **Security and sensitive data** | Entry points, the mechanisms that protect them, secrets and personal data reaching a sink | `security-mapper`: [references/security-boundaries.md](references/security-boundaries.md) |
| **Written rules** | Rules in the team's instructions and docs whose current enforcement can miss | You build the rule list; `intent-miner` finds each rule's enforcement and gap: [references/intent-sources.md](references/intent-sources.md) |
| **Duplication and doc comments** | Copied business rules and documentation coverage | `quality-scout`, Full option only: [references/duplication-and-docs.md](references/duplication-and-docs.md) |

Without the subagents, do their jobs yourself following the same references.

## Cost

Onboarding reads a lot, and the user pays for it in their agent's tokens and
in their Abstraction usage. Agree on the scope before the expensive part
(step 1), and keep the run cheap:

- **AQL probes are cheap.** A query through `run_check` is evaluated without
  a model. Prefer a probe to reading code when the question is structural.
- **`ask` is expensive.** Each call is a full agent run on Abstraction's side.
  Use it only to find code you can't name.
- **Never run agent steps during onboarding.** Running one through
  `run_check` is a billed model call, and on main it proves nothing.
- **Results go to files.** Read their summary and a sample with a script, and
  never read a result file whole into your context. Narrow a query by area or
  threshold rather than paging through thousands of rows.
- **Give each subagent only its share**: the workspace, the scope the user
  chose, and what it needs from you (the miner gets the rule list).
- **Report what the run used** at the end: each subagent's tokens when your
  harness shows them, and how many `run_check` and `ask` calls you made.

## 1. Connect and agree on the scope

- Read the `origin` remote. Call `list_workspaces` and find the entry whose
  `Packages` rows name that repository. Its output can be large; when it goes
  to a file, grep it for `owner/name`. Several entries can track the same
  repository, so ask which one the team uses.
- Compare the workspace's analysed commit with the local `HEAD`. `run_check`
  evaluates the analysed commit, so if code you are about to cite has changed
  since then, say so.
- `run_check` needs editor or admin. If it is refused, stop and ask for access.
  The rest of the plan depends on it.

**Agree on the scope before reading further.** Everything up to here is
cheap; the subagents are not. On a repository of about 15,000 files, one rule
sweep alone used roughly 300,000 tokens and eight minutes. Count the
repository's tracked source files, then offer these options, with your
recommendation for this repository's size:

| Option | What runs | Good for |
|---|---|---|
| Quick | No subagents: the seams pass, the rule list, and the headers of guard scripts and CI steps | A first look, or a tight budget |
| Standard | Adds `domain-mapper`, `security-mapper` and `intent-miner` | Most repositories |
| Full | Adds `quality-scout` | Teams that also want the duplication and doc-comment numbers |

Offer to limit any option to some directories or packages. Don't start the
subagents until the user has chosen, unless they already said how much to
spend. If a job is running long without an agreed scope, stop and report what
you have rather than widening it.

## 2. Gather the candidates

**In Abstraction**, read what is already set up:

- `list_checks`. Checks tagged `system` run on every review. Checks tagged
  `suggestion`, with negative ids, are built-in suggestions. Any other check is
  the team's own; read it before proposing a rule that overlaps with it.
- `list_insights`, and `get_insight` for anything in the areas you will touch.
- `.abstraction/checks/*.abstrcheck.yaml` files in the repository.

**Build the rule list yourself.** Read the agent instructions (`CLAUDE.md`,
`AGENTS.md` at every depth, Cursor and Copilot rules) and the architecture
docs and decision records. Your harness may already have the root
instructions loaded. Quote each rule with its `file:line`. Where a rule file
or rule applies to one directory, note it: that makes it a local check.

**Run the seams pass** as [references/seams.md](references/seams.md)
describes. It is a few AQL probes and needs nothing written down.

**Start the subagents the chosen option includes, in parallel.** Pass each the
workspace and the scope; pass `intent-miner` the rule list.

- `domain-mapper` returns business-invariant proposals.
- `security-mapper` returns security proposals and the entry points that skip
  a mechanism.
- `intent-miner` returns each rule's enforcement and gap, the rules it found
  only in code comments, and gateways that shared test setup implies.
- `quality-scout` (Full only) returns duplication and doc-comment proposals.

On Quick, read the header comments of the guard scripts and the CI steps
that grep or fail the build yourself, enough to fill the ledger's gap column.

## 3. Build the ledger

Record one row per rule or proposal:

| Rule (quoted) | Source | Lens | Shape | Enforced today by | Gap |
|---|---|---|---|---|---|

**Shape** is one of: layering, gateway, obligation, ordering, tag flow, text,
runtime or judgement. The reference
[intent-sources.md](references/intent-sources.md#shapes) defines them.

**Translate, don't drop.** A runtime or text rule usually has a structural
part a check can hold: its single home, the guard every path must pass, the
order of check and write, the tests on its code. Record that part as its own
row; the rest stays with the tool that enforces it today.

**Gap** is specific: "nothing", or the way the current enforcement can miss.
Text matching misses in predictable ways:

- **Directories.** A CI step that greps `src/lib src/app/api` misses the pages
  next to them.
- **Import forms.** A pattern for `from '…'` misses a dynamic `import('…')`, a
  `require`, a re-export and a relative path.
- **Indirection.** A rule about who calls a function, enforced by checking who
  imports it, misses wrappers, re-exports and callbacks.
- **Ratchets.** A guard that compares a count against a baseline can let a new
  violation through if an old one is fixed in the same pull request.

## 4. Pick the candidates

A candidate is worth a check when:

1. **Its shape is one checks are good at**: layering, gateway, obligation,
   ordering or tag flow.
2. **It has a gap**: it isn't enforced, or its enforcement can miss in a way
   you can name. Don't add a check that duplicates sound enforcement.
3. **Breaking it is costly**: law, money, security, tenant isolation, or a
   broken build or bundle. The team's wording ("hard rule", "never") and the
   incidents its guard scripts describe tell you how costly.

Pick three to five across the lenses, highest stakes first. A good first set
usually has the top business invariant, the top security mechanism, one or
two seams, and the written rule with the most striking gap.

**Prefer AQL steps.** An agent step costs a model run on every pull request
it applies to, and its verdict can vary between runs. Propose one only when
the rule matters a lot (security, law, money), AQL can't express it, and
filters keep it to a small scope: an entity tag, a function role or a narrow
path. Domain review of the highest-stakes business module, gated by its path,
is the typical case (see the business reference). Use a smaller model and low
effort unless the rule needs more, and tell the user what it costs.

## 5. Confirm the requirements

Before you write a query, state each candidate as a requirement: one plain
sentence in the team's words, naming the sets it relates ("Only
`lib/posting` calls the engine's posting functions"). Ask the user to confirm
it when any of these hold:

- **Sources disagree.** For example, a doc says one module and the newest
  guard script says another.
- **The rule is inferred**: from a seam, shared mocks or package boundaries,
  and nobody wrote it down.
- **The scope is unclear**, such as which directories count as "core".
- **The wording and the code differ on purpose.** "Every posting path
  validates the balance", but committing an already validated draft doesn't.
  Show both readings and recommend one.
- **Exceptions exist that nobody listed.**

Don't ask about rules that are clear and uncontested. Use the confirmed
wording as the check's comment.

### How to ask

You ask at two points: here, and when deciding how each rule lands (step 8).
The user hasn't seen what you or the subagents read, so give them the context
before the question.

1. **Write a short pre-read in the chat first**, one block per decision:
   - the requirement in one plain sentence, and where it comes from (a quote
     and its `file:line`);
   - what the code does today, with numbers and two or three concrete
     examples;
   - each option and what it changes: what goes into the check file, what
     fails on pull requests, and what someone has to do later;
   - your recommendation and why.

   Put long lists, such as every violation or every public entry point, in a
   temporary file outside the repository and give its full path, rather than
   pasting them.
2. **Make each question stand on its own.** A question dialog can hide the
   text written before it. Name the rule, the scope and the numbers in the
   question itself. Not "Accept the 35 as is?", but "35 API routes skip the
   auth wrapper and look public on purpose (health check, a calendar feed
   authenticated by a token in its URL, signed webhooks). Allow-list them by
   name in the check?" Give the question a header that says what it decides.
3. **Say each option's consequence** in a few words: what the check will
   allow, fail on or leave to later.
4. **Show the result.** If your question tool can show a preview beside each
   option, put the concrete outcome there: the check's diagram and query, the
   allow-list, or the code change.
5. **Ask few questions, most important first.** At most four at a time. Leave
   out the ones with an obvious answer, and say what you assumed instead.

## 6. Draw on the built-in suggestions

The built-in suggestions (the checks with negative ids in `list_checks`) are
a source of ideas, not a list to work through. The team's own rules and
conventions come first.

- **Adapt what fits.** Where a suggestion's idea matches a candidate, rewrite
  it with the team's own names and mechanisms. From then on it is one of the
  team's checks, presented like any other.
- **Look at the code before assuming a convention.** File names are lower
  case only if most of the repository's own files are, or a linter enforces
  it. A React codebase names its components in PascalCase on purpose.
- **Don't report on the built-ins.** Say nothing about which ones you used
  and which you left out, unless the user asks.

## 7. Validate each candidate

Follow the `abstraction-checks` workflow for each candidate, including
*Proving it can fail*. Do not skip that step during onboarding. A first check
that passes because its operand matched nothing makes the team stop trusting
every later check.

- **Copy the operands from what the team wrote**: the guard script's
  allow-list, the CI step's exemptions, the paths in the docs. Then show where
  Abstraction's set goes beyond theirs.
- **Confirm each finding by opening the file** before you show it. Say whether
  it is a real violation, an exception the team hasn't written down, or a gap
  in their current enforcement, and why their tool missed it.
- **Measure coverage before you trust a pass.** A check's `checked` count is
  how many roots it examined. Compare it with a count of your own (grep for
  the route files or handlers the rule is about). A check that examined 7
  roots in a codebase with 1,300 route files has said nothing about the rest.

Known traps:

- `filterNameExact`, `filterName` and `filterInFileWithName` take exactly one
  pattern; extra arguments are ignored. For several names use
  `filterNameAny`. To allow several places, subtract each one with its own
  `filterNotIn`.
- `setTestVisibility(TestVisibility.Only)` carries into fan-outs: after
  `callees()` of test code, reset it with `setTestVisibility(Exclude)` or the
  result keeps only test code.
- In TypeScript and JavaScript, a method call on a receiver of unknown type
  can resolve by name to a dependency's declaration (`controller.abort()` to
  an SDK's `abort`), so callers of a dependency overcount. State SDK rules
  over imports (`files().filterImports("stripe")`) in those languages.
- Calls made at module level (`export const GET = withAuth(handler)`) have no
  caller, so `callers()` and `duringCallsTo` miss wrapper-style handlers. Fall
  back to imports and say the rule is weaker.

## 8. Decide how each rule lands

A rule that passes on main lands at `fail`. Most rules don't pass yet: the
code follows them in most places but not all. For each of those, show the
author the violations and recommend one of the options below. Ask as
[How to ask](#how-to-ask) describes, with a pre-read first.

| Option | When | How |
|---|---|---|
| **Fix first** | A few violations, each a small, mechanical change: swap a call for the sanctioned one, move an import | Propose the exact change for each one. With the author's OK, make it in a small pull request of its own, or in the check's pull request if the repository's rules allow that. The check then lands at `fail`. |
| **Ratchet** | Many violations, or fixes that need design work | List today's violations by name as exemptions in the query, each with a `//` comment, and say the list may only shrink. The check fails on any new violation. This is stricter than a count baseline, because a new violation can't take the place of a fixed one. |
| **Report only** | The rule itself is still being discussed | `warning` severity reports without failing pull requests; `info` only records. |

Mixing them is often right: fix the easy ones and put the rest in a ratchet.
Call out separately any violation that looks like a real bug rather than a
style slip; it may deserve a fix whatever happens to the check. Don't change
code without the author's OK.

## 9. Deliver

Ask before opening the pull request. Then:

- Follow the repository's own contribution rules in the check file, any fix
  and the pull request: commit format, punctuation, language, and any policy
  on disclosing AI assistance.
- Put cross-cutting rules in `.abstraction/checks/<topic>.abstrcheck.yaml` at
  the repository root, and rules about one package under that package's root,
  grouped by topic (`abstraction-checks` → *Committing the check file*).
- **Draw each check.** Directly above each check in the file, add a YAML
  comment with a small diagram of what it enforces: the sets by name or path,
  and the edge the rule forbids (`--X-->`) or requires (`-->`), plus any
  exemptions. Keep it to plain ASCII, at most about 8 lines of 72 columns.
  Put the same diagram in the pull request description, in a code block. Leave
  it out of the report to the user, where each check's one-sentence rule
  explains it.

  ```yaml
  checks:
    # any file --X--> stripe SDK
    # any file -----> src/billing/stripe/** -----> stripe SDK
    - name: stripe-only-through-billing
      ...
    # every caller of the ledger writer
    #   --> validateBalance                 (on every path)
    - name: postings-validate-balance
      ...
    # after commitTransaction --X--> any further database write
    - name: related-writes-commit-together
      ...
  ```
- If any step will report findings on the pull request, tell the user before
  you open it.

## Reporting back

Report in this order:

1. **The headline finding**: what Abstraction found that their tooling
   misses, with its file and line, and why their tooling missed it.
2. **The checks**: the file path, and for each check its lens, its rule in one
   sentence, its verdict on main, its current findings and how it lands
   (fixed, ratchet or report only).
3. **Quick fixes**: each proposed change, with its file and why it's safe.
4. **By lens**, briefly: the seams found and the ones that already hold; the
   business invariants and how well the business core is tested; the security
   mechanism per OWASP category and the entry points that skip one (never
   call one a vulnerability before a person has looked); duplication and doc
   comments if they ran.
5. **The rule ledger**, shortened to the rows with a gap. Offer the full
   version.
6. **Decisions for the user**: requirements still to confirm, findings you
   couldn't classify, exceptions, and severities.
7. **What the run used**: the option chosen, tokens per subagent where
   known, and the number of `run_check` and `ask` calls.
