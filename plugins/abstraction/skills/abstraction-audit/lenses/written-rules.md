# Written rules and how they are enforced

The written-rules lens has two halves. You build the rule list from the
team's instructions and docs, where nearly every rule is stated. Then the
`intent-miner` subagent, or you, finds how each rule is enforced today and how
that enforcement can miss, which is where the most striking findings come
from. Search tracked files only, and skip vendored, generated and dependency
directories.

## The rule list

### Agent instructions

Files: `CLAUDE.md`, `AGENTS.md`, `GEMINI.md`, `CONVENTIONS.md`,
`.github/copilot-instructions.md`, `.github/instructions/*.instructions.md`,
`.cursor/rules/*.mdc`, `.cursorrules`, `.windsurf/rules/*`, `.clinerules`, at
every depth, and project skills (`.claude/skills/*/SKILL.md`), which often hold
domain rules.

- Look for "never", "always", "only", "must", "goes through", "is the only",
  "don't … directly".
- **Scope comes from location.** A rule in `billing/AGENTS.md`, or in a Cursor
  or Copilot rule whose `globs` or `applyTo` covers one directory, is about
  that directory. That often makes it a local check.
- Agent instructions are usually the newest source. Where they contradict an
  older doc, note both.
- Skip personal files (`CLAUDE.local.md`) and rules about how the agent should
  behave (tone, commit messages).

### Architecture docs and decision records

Files: `ARCHITECTURE.md`, `docs/architecture*`, `docs/adr/`, `doc/adr/`,
`docs/decisions/`, `rfcs/`, `DECISIONS.md`, and the architecture section of a
README or `CONTRIBUTING.md`.

- Read accepted records only, and follow "superseded by" links.
- The rule is in *Decision*; the reason, which goes in the check's comment, is
  in *Context* and *Consequences*.
- A decision log moved out of the repository often survives in git history;
  the stub usually names the commit (`git show <sha>:DECISIONS.md`).
- Check that an old record's names still exist before using them.

## How each rule is enforced today

### Guard scripts, CI steps and hooks

Files: `scripts/check*`, `scripts/lint*`, `tools/`; Makefile, Taskfile or
`package.json` targets named check, lint, guard or verify; workflow steps that
run `grep`, `rg` or a script; `.pre-commit-config.yaml`, husky and lefthook.

- **List rule registers first.** A directory with one file per rule is the
  team's own index of rules.
- **Read the header comment, not the body.** It usually gives the rule, the
  incident behind it and the allow-list, which become your operands. A long
  script often lists all its checks in its header.
- **Name the gap.** Text matching misses directories it doesn't scan, import
  forms it doesn't match (dynamic `import()`, `require`, re-exports, relative
  paths), and calls through wrappers.
- **Record each guard's baseline**, because it decides how much the guard
  enforces:
  - *none*: the count is 0 and any match fails;
  - *count ratchet*: the total may not rise, so fixing one old site lets one
    new one in;
  - *file set*: no new file may break the rule, but listed files may add more;
  - *edge ratchet*: each (file, target) pair is tracked;
  - *frozen*: old files are exempt and new ones are checked.
- **Collapse families.** A directory of 150 generated rules is one candidate.

### Lint and architecture tools

| Ecosystem | Where the rules live |
|---|---|
| JS/TS | ESLint `no-restricted-imports`, `import/no-restricted-paths`, `eslint-plugin-boundaries`, Nx `@nx/enforce-module-boundaries`, `dependency-cruiser` |
| Python | `import-linter` contracts, Tach (`tach.toml`) |
| Go | `depguard` and `gomodguard` in `.golangci.yml`, `go-arch-lint` |
| JVM and .NET | ArchUnit, Spring Modulith, Konsist, NetArchTest |
| Any | Semgrep rules, Danger |

These check imports, not calls, and only the import forms and directories
they're configured for. Check also how CI runs them: a lint step with
`--quiet` hides every warning-level rule. When a tool enforces a rule soundly,
record it as handled.

### Runtime enforcement

Triggers, row-level security, constraints and middleware hold a rule while the
code runs. Record them as enforced at runtime, and pass the business ones to
the business lens, which turns them into their guard and home.

## Two more searches

- **Contract comments.** Module headers and doc comments that state a rule:
  "must never import", "only … may call", "is the only writer of", "call
  through X", "server-only", `@deprecated`. Search comment lines only (lines
  starting `//`, `#`, `*`, `/*`, `--`, `"""`). Few rules come from here, but they are
  precise, and they are often the ones nothing enforces.
- **Shared test setup.** If every test of a layer mocks the same module, that
  module is a gateway nobody wrote down. One look at the shared setup and
  helpers is enough; don't read the test suite.

## What to return

1. **Candidates** ([candidate.md](../candidate.md)), one per rule.
   Layering, gateway, obligation and ordering rules first. Give each guard's
   baseline kind and size under *Gap*.
2. **Rules found only in comments**, each with its `file:line`.
3. **Gateways implied by shared test setup**, with the evidence, marked
   *inferred*.
4. **Contradictions**: sources that disagree, with both quotes, including
   docs that claim enforcement the tooling doesn't do.
