---
name: abstraction-onboarding
description: First session with Abstraction on a repository. Audit it where Abstraction is strongest — the team's wrappers around SDKs and capabilities, its business invariants, its security mechanisms, and the written rules its current tooling can miss — turn the best three to five rules into checks validated against main, agree with the author how each one lands, and propose them as a check file. Use when someone has just connected a repository, asks what Abstraction can do for their codebase, or wants the rules in their CLAUDE.md, AGENTS.md or contributing guide enforced on every pull request.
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
2. **Three to five validated checks** in one check file, each saying in plain
   words what it enforces, proposed as a pull request.
3. **A plan for each rule that has violations today**: fixed now, let in
   through a ratchet, or only reported, chosen with the author.
4. **A rule ledger**: the rules found, where each is enforced today, and the
   gap.

When the audit finds nothing their tooling misses, or fewer than three
candidates worth a check, say so and why rather than stretching weaker ones
to fit.

Onboarding runs two skills in turn. `abstraction-audit` finds the candidates,
and `abstraction-checks` turns the chosen ones into checks. Load both, and
load `abstraction-aql` before writing a query. When the run finds folders
Abstraction shouldn't analyse or review, `abstraction-repo-config` writes
the rules for them.

## 1. Connect and agree on the scope

Do the audit's *Before you start*: find the workspace, compare its analysed
commit with `HEAD`, confirm you can run checks, and read what is already set
up, including `.abstraction/config.yaml` if the repository has one.

As you read the workspace, note what Abstraction shouldn't analyse or
review: example projects or vendored copies listed as packages, generated
code, fixtures. They belong in the repository config, not in an exemption
in every check.

**Agree on the scope before reading further.** Everything up to here is
cheap; the lenses run by subagents are not. Count the repository's tracked
source files, then offer these options, with your recommendation for this
repository's size:

| Option | Lenses | Good for |
|---|---|---|
| Quick | Seams, and written rules in their light form. No other lenses and no subagents | A first look, or a tight budget |
| Standard | Adds business invariants, security, and the full written-rules lens | Most repositories |
| Full | Adds quality: duplication and doc comments | Teams that also want those numbers |

Offer to limit any option to some directories or packages. Don't start the
subagents until the user has chosen, unless they already said how much to
spend.

## 2. Audit

Run `abstraction-audit` with the lenses the option includes and the agreed
scope, through its merge step. Skip its report: you report at the end. You
now have one ledger of candidates, each marked worth a check, *handled* or
*not a check*.

## 3. Pick three to five

From the candidates worth a check, pick three to five across the lenses,
highest stakes first. A good first set usually has the top business
invariant, the top security mechanism, one or two seams, the written rule
with the most striking gap, and an ordering rule when the audit found one.

Leave candidates marked *deferred: needs value flow* out of the first check
file. List them in the report as rules to add once value-flow queries are
generally available.

Prefer AQL steps. Propose at most one agent step, usually the domain review
of the highest-stakes business module, gated by its path (the business lens
describes it), and say what it costs.

## 4. Build each check

Follow `abstraction-checks` for each pick, starting from its candidate:
confirm the requirement, validate it on main, prove it can fail, and decide
how it lands. Don't skip *Proving it can fail* for an AQL step during
onboarding. A first check that passes because its operand matched nothing
makes the team stop trusting every later check. An agent step counts as
validated only once a pre-review has seen it fail, as *Proving it can fail*
describes; until then, report it as untested and leave it out of the
validated count.

When a check's findings or exemptions fall in generated, vendored or example
code, note the folder for the repository config too. Keep the check's
exemption for now: the config changes what main shows only once it is
merged and main is analysed again.

Gather the questions across all the picks before you ask, rather than
stopping for each check: the requirements to confirm first, then how each
rule lands. Ask them as `abstraction-checks` → *How to ask* describes.

## 5. Deliver

Ask before opening the pull request. Then write the check file as
`abstraction-checks` → *Committing the check file* describes, and describe
each check in the pull request in the same plain words. If
any step will report findings on the pull request, tell the user before you
open it.

If you noted folders for the repository config, follow
`abstraction-repo-config` and propose the config as a pull request of its
own.

## Reporting back

Report in this order:

1. **The headline finding**: what Abstraction found that their tooling
   misses, with its file and line, and why their tooling missed it. When
   there is none, say so here.
2. **The checks**: the file path, and for each check its lens, its rule in one
   sentence, its verdict on main (or *untested*), its current findings and
   how it lands (fixed, ratchet or report only).
3. **Quick fixes**: each proposed change, with its file and why it's safe.
4. **The repository config**, when you proposed one: its rules, as
   `abstraction-repo-config` reports them.
5. **By lens**, briefly, as the audit's report describes.
6. **The rule ledger**, shortened to the rows with a gap. Offer the full
   version.
7. **Decisions for the user**: requirements still to confirm, findings you
   couldn't classify, exceptions, and severities.
8. **What the run used**: the option chosen, tokens per subagent where
   known, and the number of `run_check` and `ask` calls.
