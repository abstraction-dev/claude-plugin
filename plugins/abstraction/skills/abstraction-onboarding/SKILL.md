---
name: abstraction-onboarding
description: First session with Abstraction on a repository. Find its workspace, read the rules the team already wrote down and how each one is enforced today, measure duplication and doc comments, map the security boundaries against the OWASP Top 10, confirm the unclear requirements with the user, and turn the rules that call-graph and import analysis enforce better than grep into a first set of checks. Use when someone has just connected a repository, asks what Abstraction can do for their codebase or which checks they should have, or wants the rules in their CLAUDE.md, AGENTS.md or contributing guide enforced on every pull request.
---

# Abstraction onboarding

A team that connects a repository already has rules. They are written in its
agent instructions, contributing guide and architecture docs, and some are
enforced by a linter, a guard script, a grep step in CI or a database trigger.
Onboarding is about finding those rules, not making up new ones, and showing
where Abstraction enforces them better than what the team has now.

By the end of the session, the team should have:

1. **A rule ledger**: every rule they wrote down, where it is enforced today,
   and the gap, if there is one.
2. **One finding their current tooling misses**, confirmed by reading the
   code. This comes first in the report, because it shows what the rest is
   worth.
3. **Three to five validated checks** in one check file, each with a small
   diagram of what it enforces, proposed as a pull request.
4. **A plan for each rule that has violations today**: fixed now, let in
   through a ratchet, or only reported, chosen with the author.
5. **Duplication and doc-comment numbers**, with a check proposed where the
   team's own code shows it cares.
6. **A map of the security boundaries**: entry points, the mechanisms that
   protect them, and the entry points that skip a mechanism, for a person to
   look at.

This skill decides what to build. To build each check, follow the
`abstraction-checks` skill, and load `abstraction-aql` before writing a query.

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
- **Give each subagent only its share**: the families, areas and questions it
  needs, and the scope the user chose.
- **Report what the run used** at the end: each subagent's tokens when your
  harness shows them, and how many `run_check` and `ask` calls you made.

## 1. Connect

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
cheap; the sweeps in step 2 are not. On a repository of about 15,000 files,
the rule sweep alone used roughly 300,000 tokens and eight minutes. Count the
repository's tracked source files, then offer the user these options, with
your recommendation for this repository's size:

| Option | What runs | Good for |
|---|---|---|
| Quick | No subagents. Agent instructions, decision records, lint config, guard scripts and CI steps only; two or three checks | A first look, or a tight budget |
| Standard | The rule sweep and the security mapping | Most repositories |
| Full | The rule sweep, the security mapping and the duplication and doc-comment scout | Teams that also want the quality numbers |

Offer to limit any option to some directories or packages. Don't start the
sweeps until the user has chosen, unless they already said how much to
spend. If the user hasn't chosen a scope and a sweep is running long, stop
and report what you have rather than widening it.

## 2. Read what is already there

**In Abstraction:**

- `list_checks`. Checks tagged `system` run on every review. Checks tagged
  `suggestion`, with negative ids, are built-in suggestions that are not
  enabled yet. Any other check is the team's own; read it before proposing a
  rule that overlaps with it.
- `list_insights`, and `get_insight` for anything in the areas you will touch.
- `.abstraction/checks/*.abstrcheck.yaml` files in the repository.

**In the repository**, collect every rule the team has written down and every
piece of code that enforces one. Teams state intent in eight families of
places: agent instructions, decision records, architecture-enforcement
config, guard scripts and CI steps, tests, contract comments in code,
ownership and structure, and runtime enforcement.
[references/intent-sources.md](references/intent-sources.md) lists where each
family lives, what it yields and what to skip. Sweep every family.

**Duplication and doc comments** are properties most teams care about but
rarely write down as rules. Measure them as
[references/duplication-and-docs.md](references/duplication-and-docs.md)
describes, and bring its proposals into step 4 as candidates.

**Security boundaries.** Map the entry points and the mechanisms the team
built to protect them, as
[references/security-boundaries.md](references/security-boundaries.md)
describes, and bring its proposals into step 4. This is not a vulnerability
audit: it proposes checks that every path goes through the team's own
mechanisms, using the OWASP Top 10 as a checklist.

Run only the jobs the chosen option includes. If the `intent-miner`,
`quality-scout` and `security-mapper` subagents are available, run the chosen
ones in parallel:
- the miner returns the ledger rows of step 3;
- the scout returns duplication and doc-comment proposals;
- the mapper returns security proposals and the entry points that skip a
  mechanism.

Each keeps its files out of your context. Pass each one the workspace and
anything the user has told you. On a large repository, run one miner per
family. Without the subagents, do the three jobs yourself following the
references.

## 3. Build the rule ledger

Record one row per rule:

| Rule (quoted) | Source | Shape | Enforced today by | Gap |
|---|---|---|---|---|

**Shape** is one of these: layering (A never imports B), gateway (only X calls
Y), obligation (every X calls Y), text (literals, formatting, naming), runtime
(data state), or judgement. The `abstraction-checks` skill's *Choosing the
tool* table maps each shape to the right tool.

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

A rule is a good first check when all three of these hold:

1. **Its shape is AQL's**: layering, gateway or obligation.
2. **It has a gap**: it is not enforced at all, or it is enforced by text
   matching with a gap you can name. Don't add a check that duplicates sound
   enforcement; it only adds a second place where the rule can go out of date.
3. **Breaking it is costly**: law, money, security, tenant isolation, or a
   broken build or bundle. The team's own wording ("hard rule", "never") and
   the incidents a guard script describes tell you how costly.

Rank by consequence and pick three to five. Leave text rules in the linter or
guard script; name them in the ledger as handled.

**Prefer AQL steps.** An agent step costs a model run on every pull request
it applies to, and its verdict can vary between runs. Propose one only when
all three of these hold:

- the rule matters a lot (security, law, money);
- AQL can't express it;
- filters keep it to a small scope: an entity tag (`auth_token`,
  `payment_card`), a function role (`auth_check`, `http_handler`) or a narrow
  path, so it runs only on the pull requests that touch that code.

Use a smaller model and low effort unless the rule needs more. Tell the user
what it costs.

## 5. Confirm the requirements

Before you write a query, state each candidate as a requirement: one plain
sentence in the team's words, naming the sets it relates ("Only
`lib/posting` calls the engine's posting functions"). Ask the user to confirm
it when any of these hold:

- **Sources disagree.** For example, a doc says one module and the newest
  guard script says another.
- **The rule is inferred.** It comes from shared mocks or package boundaries,
  and nobody wrote it down.
- **The scope is unclear**, such as which directories count as "core".
- **The wording and the code differ on purpose.** "In the same function", but
  the code delegates one call down. Show both readings and recommend one.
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

- **Adapt what fits.** Where a suggestion's idea matches a rule in the ledger
  or a convention the code visibly follows, rewrite it with the team's own
  names and mechanisms and add it to the candidates. From then on it is one of
  the team's checks, presented like any other.
- **Look at the code before assuming a convention.** File names are lower
  case only if most of the repository's own files are, or a linter enforces
  it. A React codebase names its components in PascalCase on purpose.
- **Don't report on the built-ins.** Say nothing about which ones you used
  and which you left out, unless the user asks.

**Measure coverage before you trust a pass.** A check's `checked` count is how
many roots it examined. Compare that number with one you count yourself
(grep for the route files, handlers or entry points the rule is about). A
check that examined 7 roots in a codebase with 1,300 route files has said
nothing about the rest. When roles miss the codebase's handlers, select them
another way (by file and name) in the adapted query.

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
- **`filterNameExact`, `filterName` and `filterInFileWithName` take exactly one
  pattern.** For several names use `filterNameAny`. To allow several places,
  subtract each one with its own `filterNotIn`.

## 8. Decide how each rule lands

A rule that passes on main lands at `fail`. Most rules don't pass yet: the
code follows them in most places but not all. For each of those, show the
author the violations and recommend one of the options below. Ask as
[How to ask](#how-to-ask) describes, with a pre-read first.

| Option | When | How |
|---|---|---|
| **Fix first** | A few violations, each a small, mechanical change: swap a call for the sanctioned one, move an import | Propose the exact change for each one. With the author's OK, make it in a small pull request of its own, or in the check's pull request if the repository's rules allow that. The check then lands at `fail`. |
| **Ratchet** | Many violations, or fixes that need design work | List today's violations by name as exemptions in the query, with a `//` comment that the list may only shrink. The check fails on any new violation. This is stricter than a count baseline, because a new violation can't take the place of a fixed one. |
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
  the repository root, grouped by topic (`abstraction-checks` → *Committing
  the check file*).
- **Draw each check.** Directly above each check in the file, add a YAML
  comment with a small diagram of what it enforces: the sets by name or path,
  and the edge the rule forbids (`--X-->`) or requires (`-->`), plus any
  exemptions. Keep it to plain ASCII, at most about 8 lines of 72 columns.
  Put the same diagram in the pull request description, in a code block. Leave
  it out of the report to the user, where each check's one-sentence rule
  explains it.

  ```yaml
  checks:
    # src/core/**, src/app/**    --X--> src/plugins/**
    # src/app/plugin-routes/<id>/ -----> src/plugins/<id>/ only
    - name: core-never-imports-plugins
      ...
    # any package --X--> stripe SDK
    # any package -----> billing.Service -----> stripe SDK
    - name: stripe-only-through-billing
      ...
    # every handler in api/**/route.ts
    #   --> requireSession --> MFA check      (on every path)
    - name: routes-require-a-session
      ...
  ```
- If any step will report findings on the pull request, tell the user before
  you open it.

## Reporting back

Report in this order:

1. **The headline finding**: what Abstraction found that their tooling
   misses, with its file and line, and why their tooling missed it.
2. **The checks**: the file path, and for each check its rule in one
   sentence, its verdict on main, its current findings and how it lands
   (fixed, ratchet or report only).
3. **Quick fixes**: each proposed change, with its file and why it's safe.
4. **Duplication and doc comments**: the numbers, and the checks proposed or
   why none were.
5. **Security boundaries**: the mechanism found per OWASP category, and the
   entry points that skip a mechanism. Never call one of those a
   vulnerability before a person has looked.
6. **The rule ledger**, shortened to the rows with a gap. Offer the full
   version. Name the families that yielded nothing.
7. **Decisions for the user**: requirements still to confirm, findings you
   couldn't classify, exceptions, and severities.
8. **What the run used**: the option chosen, tokens per subagent where
   known, and the number of `run_check` and `ask` calls.
