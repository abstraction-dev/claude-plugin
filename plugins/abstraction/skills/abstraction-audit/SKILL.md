---
name: abstraction-audit
description: Look at a codebase through one or more lenses — the team's wrappers around SDKs and capabilities, its business invariants, its security mechanisms, its written rules and how each is enforced, duplication and doc comments — and return the rules worth enforcing as candidates, each probed against main with AQL. Finds rules to hold, not bugs or vulnerabilities. Use when asked which checks a codebase or one area of it should have, how well its written rules are enforced, where its SDK wrappers are bypassed, or which entry points skip its auth. The abstraction-onboarding skill runs it on a first session, and abstraction-checks turns its candidates into checks.
---

# Abstraction audit

An audit finds the rules a codebase lives by and how well each one is held
today. It looks through lenses, each with a method of its own, and returns
**candidates**: rules worth a check, each probed against main with AQL, in
the format [candidate.md](candidate.md) defines. It changes nothing in the
repository or in Abstraction. `abstraction-checks` turns the candidates the
user picks into checks.

It is not a bug hunt or a vulnerability audit. Finding defects in a change is
the pull request review's job. Load `abstraction-aql` before writing a query.

## What checks are good at

| Strong: lead with these | Weak: leave them to other tools |
|---|---|
| Who may call or import what: gateways, layering | Text and literals inside expressions: a linter |
| What every path must pass: `duringCallsTo` obligations | Runtime values, such as totals that must balance: tests and database constraints |
| Order within a flow: what never happens after a call, what a claim must be settled by | Vulnerable dependencies: a dependency scanner |
| Sensitive data reaching a sink, by parameter tag: no logger takes a `password` | Formatting and naming inside a file: a linter or formatter |
| | Idioms of one language: every lock released, no deprecated identifier, no import cycle: a linter |
| | One function's behaviour or calls: "`Pick` ignores the request count": a unit test |
| | An outcome of running the code: "a repeated report bills once": an integration test |

A rule that mixes both keeps its structural part as a candidate and leaves
the rest where it is ([candidate.md](candidate.md#shapes)).

## Ordering yes, value flow sparingly

**Look for ordering rules in every lens.** They are rarely written down and
rarely enforced, and grep can't express them, so they are where a check adds
the most. The [business lens](lenses/business.md#3-ordering-rules) says where
they hide and which forms hold.

**Value-flow queries are experimental.** `valueDownstream`,
`valueUpstream`, `valueOrigins` and `valueSinks` are not yet stable. Until
they are generally available, avoid them unless the query is small and
targeted: a few named sources and sinks in one module.

- State sensitive-data rules over parameter tags, which are cheap and
  reliable: `functions().filterRole(Role.Logger).filterHasParam(parameters().filterTag(Tag.AuthToken))`.
- A rule that needs a broad value-flow query ("the tenant id that scopes
  this client comes only from the session", "personal data reaches the
  vendor only through `redact()`") is still a candidate: record its source
  and sink sets, mark its landing *deferred: needs value flow*, and don't
  run the broad query.
- Tags come from a classifier and cover kinds of data, not free text. A
  `note` or `comment` a user types carries no tag, so a tag rule says nothing
  about it; read the payloads sent to third parties yourself.

## The lenses

In order of value:

| Lens | What it finds | Method | In Claude Code |
|---|---|---|---|
| **Seams** | The team's wrapper around an SDK or capability (logging, configuration, HTTP, database, processes, files, LLMs, payments), and the code that goes around it | [lenses/seams.md](lenses/seams.md) | You: a few cheap probes |
| **Business invariants** | The single writer of each piece of state, the guard on every path that changes it, the order of check and write, the tests on the business core | [lenses/business.md](lenses/business.md) | `domain-mapper` |
| **Security and sensitive data** | Entry points, the mechanisms that protect them, secrets and personal data reaching a sink | [lenses/security.md](lenses/security.md) | `security-mapper` |
| **Written rules** | Rules in the team's instructions and docs, and how their current enforcement can miss | [lenses/written-rules.md](lenses/written-rules.md) | You build the rule list; `intent-miner` finds each rule's enforcement and gap |
| **Quality** | Copied business rules and doc-comment coverage | [lenses/quality.md](lenses/quality.md) | `quality-scout` |

Run the lenses the user asked for. Asked for an audit without a lens, run
the first four. Without subagents, follow each lens's method yourself.

The written-rules lens has a light form for a tight budget: the rule list,
and the header comments of the guard scripts and of the CI steps that grep
or fail the build, with the paths and patterns each one checks, enough to
fill each candidate's gap.

## Cost

An audit reads a lot, and the user pays for it in their agent's tokens and in
their Abstraction usage. On a repository of about 15,000 files, one rule
sweep alone used roughly 300,000 tokens and eight minutes.

- **AQL probes are cheap.** A query through `run_check` is evaluated without
  a model. Prefer a probe to reading code when the question is structural.
- **`ask` is expensive.** Each call is a full agent run on Abstraction's side.
  Use it only to find code you can't name.
- **Never run agent steps.** Running one through `run_check` is a billed
  model call, and on main it proves nothing.
- **Results go to files.** Read their summary and a sample with a script, and
  never read a result file whole into your context. Narrow a query by area or
  threshold rather than paging through thousands of rows.
- **Give each subagent only its share**: the workspace, the scope, and what
  it needs from you (the miner gets the rule list).
- **Stay in the scope.** If a lens runs long, stop and report what you have
  rather than widening it.

## 1. Before you start

- **Find the workspace.** Read the `origin` remote. Call `list_workspaces`
  and find the entry whose `Packages` rows name that repository. Its output
  can be large; when it goes to a file, grep it for `owner/name`. Several
  entries can track the same repository, so ask which one the team uses.
- **Compare the workspace's analysed commit with the local `HEAD`.**
  `run_check` evaluates the analysed commit, so if code you are about to cite
  has changed since then, say so.
- **Check access.** `run_check` needs editor or admin. If it is refused, stop
  and ask for access; everything after this depends on it.
- **Read what is already set up.** `list_checks`: checks tagged `system` run
  on every review, checks tagged `suggestion` (negative ids) are built-in
  suggestions, and any other check is the team's own. Read the team's checks,
  the `.abstraction/checks/*.abstrcheck.yaml` files in the repository, and
  `list_insights` (with `get_insight`) for the areas you will touch, so you
  don't propose what already holds.
- **Agree on the scope**: the lenses and, on a large repository, the
  directories or packages. Don't start the subagents on a large repository
  until the user has agreed, unless they already said how much to spend.

## 2. Run the lenses

1. **Build the rule list yourself** when the written-rules or business lens
   is in scope, as [the written-rules lens](lenses/written-rules.md#the-rule-list)
   describes. Your harness may already have the root instructions loaded.
   Quote each rule with its `file:line`.
2. **Run the seams pass** yourself. It is a few AQL probes and needs nothing
   written down.
3. **Start the other lenses in parallel**, one subagent each, passing the
   workspace and the scope, and the rule list to `intent-miner`. Each returns
   candidates.

## 3. Draw on the built-in suggestions

The built-in suggestions are a source of ideas, not a list to work through.
The team's own rules and conventions come first.

- **Adapt what fits.** Where a suggestion's idea matches a candidate, rewrite
  it with the team's own names and mechanisms. From then on it is one of the
  team's candidates, presented like any other.
- **Look at the code before assuming a convention.** File names are lower
  case only if most of the repository's own files are, or a linter enforces
  it. A React codebase names its components in PascalCase on purpose.
- **Don't report on the built-ins.** Say nothing about which ones you used
  and which you left out, unless the user asks.

## 4. Merge the candidates

- **One ledger.** Merge the same rule found by two lenses into one candidate
  with both sources: a seam the docs also state, an auth wrapper that is both
  a written rule and a security mechanism.
- **Open the code** behind the findings you will show, and say for each
  whether it is a real violation, an exception the team hasn't written down,
  or a gap in their current enforcement, and why their tool missed it.
- **Mark each candidate** worth a check, *handled* or *not a check*
  ([candidate.md](candidate.md#worth-a-check)), and order them by stakes.

## Reporting back

When `abstraction-onboarding` runs the audit, it reports instead. Otherwise,
in this order:

1. **The most striking gap**: a finding the team's current tooling misses,
   with its file and line, and why their tooling missed it.
2. **The candidates worth a check**, highest stakes first, as the table in
   [candidate.md](candidate.md#writing-them-down).
3. **By lens**, briefly: the seams found and the ones that already hold; the
   business invariants and how well the business core is tested; the
   security mechanism per OWASP category and the entry points that skip one
   (never call one a vulnerability before a person has looked); duplication
   and doc comments if that lens ran.
4. **The rest of the ledger**, shortened to rules marked *handled* or *not a
   check*. Offer the full version.
5. **What to confirm**: sources that disagree, inferred rules, exceptions.
6. **What the run used**: the lenses, each subagent's tokens when your harness
   shows them, and how many `run_check` and `ask` calls you made.

Then offer to turn the candidates the user picks into checks with
`abstraction-checks`.
