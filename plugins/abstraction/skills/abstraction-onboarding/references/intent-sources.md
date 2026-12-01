# Where a codebase states its intent

Teams write down the rules they care about in a handful of predictable places.
This catalogue lists them, what each one usually yields, and how to tell a rule
that a check can enforce from one it can't. Sweep every family. A source that
yields nothing is still worth a line in the report ("no decision records").

Search tracked files only (ripgrep and `git ls-files` skip ignored files), and
skip vendored, generated and dependency directories.

## 1. Agent instructions

Files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `CONVENTIONS.md`,
`.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`,
`.cursor/rules/*.mdc`, `.cursorrules`, `.windsurf/rules/*`, `.windsurfrules`,
`.clinerules`, `.junie/guidelines.md`. Look at every depth, not only the root,
and in project skills (`.claude/skills/*/SKILL.md`), which often hold domain
rules.

- These are the densest source. Look for "never", "always", "only", "must",
  "goes through", "is the only", "don't … directly".
- **Scope comes from location.** A rule in `billing/AGENTS.md`, or in a Cursor
  rule or Copilot instruction whose `globs` or `applyTo` covers one directory,
  is about that directory. That often makes it a local check
  (`abstraction-checks` → *Committing the check file*).
- Agent instructions are the newest and most likely to be up to date. Where
  they contradict an older doc, trust them and note the contradiction.
- Skip personal files (`CLAUDE.local.md`) and anything that is only about how
  the agent should behave (tone, commit messages).

## 2. Decision records and architecture docs

Files: `docs/adr/`, `doc/adr/`, `docs/decisions/`, `docs/architecture/`,
`adr/`, `rfcs/`, `ARCHITECTURE.md`, `DECISIONS.md`, `docs/architecture.md`,
design docs, and the "Architecture" section of a README or `CONTRIBUTING.md`.

- Read accepted records only. Skip ones marked superseded, rejected or
  deprecated, and follow "superseded by" links to the current one.
- A decision log that was moved out of the repository often survives in git
  history: the stub usually names the commit (`git show <sha>:DECISIONS.md`).
- The rule is in *Decision*; the reason, which goes in the check's comment, is
  in *Context* and *Consequences*.
- Decision records describe structure: layers, ownership, "all X goes through
  Y", "A must not know about B". Most of them have an AQL shape.
- An old record may describe code that has since moved. Check that its names
  still exist before using them as operands.

## 3. Architecture-enforcement config

These tools are rules already written as code. Read their rules, and work out
what each tool can't see.

| Ecosystem | Tool and where its rules live |
|---|---|
| JS/TS | ESLint `no-restricted-imports`, `import/no-restricted-paths` (zones), `eslint-plugin-boundaries`, Nx `@nx/enforce-module-boundaries` (tags in `project.json`), `dependency-cruiser` (`forbidden` in `.dependency-cruiser.*`) |
| Python | `import-linter` (`.importlinter`, `[tool.importlinter]`: layers, forbidden, independence contracts), Tach (`tach.toml`), `pytestarch` |
| Go | `depguard` and `gomodguard` in `.golangci.yml`, `go-arch-lint` (`.go-arch-lint.yml`); `internal/` directories, which the compiler enforces |
| JVM | ArchUnit tests (`ArchRule`, `noClasses().that()…`), Spring Modulith (`ApplicationModules.of(…).verify()`), jMolecules, Konsist |
| .NET | NetArchTest, ArchUnitNET |
| Any | Semgrep rules (`.semgrep.yml`, `.semgrep/`), Danger (`dangerfile.*`), `cargo-deny` bans |

What these tools usually miss, which is where a check adds something:

- **Imports, not calls.** They see that A imports B, not that A reaches B
  through a wrapper, a re-export or a third module. A rule about who may
  *call* something ("only the adapter talks to Stripe") is a call-graph rule.
- **Some import forms.** Dynamic `import()`, `require`, re-exports and
  relative paths often fall outside the configured patterns.
- **Scope.** Many rules list the directories they apply to, and code outside
  those directories goes unchecked.

When a tool enforces a rule soundly, record it as handled and leave it there.

## 4. Guard scripts, CI steps and hooks

Files: `scripts/check*`, `scripts/lint*`, `tools/`, Makefile, Taskfile or
`package.json` targets named check, lint, guard or verify; steps in
`.github/workflows/*`, `.gitlab-ci.yml` and similar that run `grep`, `rg` or a
script; `.pre-commit-config.yaml`, husky and lefthook hooks.

- **List rule registers first.** Some teams keep a directory with one file
  per rule (a `checks/` folder, a directory of "one definition" rules). Its
  file list is the team's own index of rules, so read it before anything else.
- **Read the header comment of each script.** It usually gives the rule, the
  incident that led to it and the allow-list, which become your operands. A
  long guard script often lists all its checks in its header; the body below
  mostly repeats it.
- A guard that matches text (grep, regex over source) has the gaps listed
  under family 3, and usually some others: a hard-coded directory list, or a
  single quoting style.
- **Record each guard's baseline.** How much a guard enforces depends on it:
  - *none*: the count is 0 and any match fails;
  - *count ratchet*: the total may not rise, so fixing one old site lets one
    new one in;
  - *file set*: no new file may break the rule, but listed files may add more;
  - *edge ratchet*: each (file, target) pair is tracked;
  - *frozen*: old files are exempt and new ones are checked.

  Put the kind and its current size in the Gap column ("count ratchet, 390
  sites").
- **Collapse families.** A directory of 150 generated "one definition" rules
  is one ledger row: what the family enforces, how, and whether any member
  has a call-graph shape.

## 5. Tests

Tests show what properties a team cares about, but most of them check
behaviour at runtime, which a static check can't. Look for these three kinds:

- **Hand-written architecture tests.** Tests that read source files
  (`readFileSync` on source paths, `glob` over `src/`), parse an AST
  (`ts-morph`, Python `ast`, `go/parser`) or walk an import graph. Each one is
  a structural rule its team wrote by hand, and often an AQL check with fewer
  gaps. Many read source only to check text (copy, layout, CSS classes); those
  stay as tests.
- **Shared mocks and fakes.** If nearly every test of one layer mocks the same
  module (every API route test mocks the database client factory), that module
  is the gateway. "Only the gateway touches the database" is usually unwritten,
  but the team relies on it.
- **Titles stating a security or data rule.** "never logs a token", "only
  reads rows of this company", "rejects an unsigned webhook". These point to
  tag-based checks (secrets reaching loggers, personal data reaching HTTP
  clients) or obligations (handler calls the verifier). Titles about
  calculations or UI states are runtime behaviour; skip them.

Don't read every test. Search titles and helpers, then open the ones that match.

## 6. Contract comments in code

Module headers and doc comments that state a rule about the code around them:
"must never import", "only … may call", "is the only writer of", "call
through X", "do not call directly", "server-only", "must hold the lock",
`@internal`, `@deprecated`.

- These are the most precise rules in the codebase, because they name the
  module they govern. Search comment lines only (lines starting `//`, `#`,
  `*`, `"""`), since prompt strings and user-facing text use the same words.
- `@deprecated` gives a ready-made rule: the deprecated function gets no new
  callers (an allow-list of today's callers).
- Framework markers state rules too: Next.js `import 'server-only'` and
  `'use client'`, Python `_private` modules and `__all__`, Go `internal/`.

## 7. Ownership and structure

Files: `CODEOWNERS`, workspace manifests (`package.json` workspaces,
`pnpm-workspace.yaml`, `go.work`, Cargo workspaces, Gradle or Maven modules),
`.github/pull_request_template.md`.

- Package boundaries and owners suggest layering rules even when nobody wrote
  them down. Propose these only when the code already follows them; a rule
  that fails across the board is a new design, not onboarding.
- A pull request template's checklist names what reviewers look for on every
  change ("migrations are backwards compatible", "no new dependency").

## 8. Runtime enforcement

Files: migrations with triggers, row-level security policies, `CHECK`
constraints, middleware, permission decorators.

These enforce a rule while the code runs, and a check can't replace them.
Record them as enforced at runtime. They also tell you which code path
matters: if a trigger protects a table, "only the engine calls the procedure
that writes it" is a check that keeps new code from finding the trigger in
production.

## From source to ledger row

For each rule, record:

| Field | Content |
|---|---|
| Rule | The team's own words, quoted, shortened only with `…` |
| Source | `file:line` |
| Scope | The repository, or the directory or package it is about |
| Shape | One of the shapes below |
| Enforced today by | The tool, script, test or trigger, or nothing |
| Gap | How the current enforcement can miss, specifically, or none |
| Stakes | Why breaking it hurts, in the team's words when they gave one |

Shapes:

| Shape | The rule says | Example |
|---|---|---|
| layering | Code in A never imports or calls code in B | "core never imports from extensions" |
| gateway | Only X may call, import or write Y | "only the adapter talks to Stripe"; "one module writes this table" |
| obligation | Every X calls Y, or every X is wrapped by Y | "every route goes through the auth wrapper" |
| text | A literal, a name, a format or a style appears or doesn't | "no em dashes"; "money rounds with `roundOre`, never `Math.round(x * 100) / 100`" |
| runtime | A property of data or behaviour while the code runs | "every entry balances"; "locked periods reject writes" |
| judgement | Needs a reader's judgement | "keep the diff to the request" |

A text rule whose purpose is a gateway ("never hand-roll the rounding, call
`roundOre`") is a gateway: record the purpose, and the text form as the
enforcement.

When two sources state the same rule, keep one row and list both sources.
When sources contradict each other, record both and flag it for the user.
