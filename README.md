# <picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img alt="Abstraction for Claude Code" src="assets/banner-light.svg" height="40"></picture>

This plugin connects Claude Code to [Abstraction](https://abstraction.dev) and teaches it to write AQL and code checks.

- **Abstraction MCP server.** Ask Astrid about your codebase, run AQL, manage checks and read pull request reviews. You sign in with your Abstraction account in the browser the first time a tool is used.
- **`abstraction-aql` skill.** Write and debug AQL, Abstraction's query language for code structure: select code by name, follow call graphs and data flow, and assert architectural rules.
- **`abstraction-checks` skill.** Turn an architectural rule into a check that runs on every pull request, validate it against your main branch, and commit it as an `.abstraction/checks/<topic>.abstrcheck.yaml` file.
- **`abstraction-onboarding` skill.** Your first session with Abstraction on a repository. It finds the rules your team already wrote down, in agent instructions, decision records, lint config, guard scripts, tests and code comments, shows where each one is enforced today and where it can be missed, and turns the ones that call-graph analysis enforces better into a first set of checks.
- **`intent-miner` agent.** Does the reading for onboarding: sweeps the repository for those rules and returns them as a table, without filling your session with files.
- **`quality-scout` agent.** Measures duplication and doc-comment coverage, and proposes checks only where your code shows you already hold the line.
- **`security-mapper` agent.** Maps your entry points and the security mechanisms that protect them, using the OWASP Top 10 as a checklist, and proposes checks that every path goes through them.

## Install

```
/plugin marketplace add abstraction-dev/claude-plugin
/plugin install abstraction@abstraction
```

Then run `/mcp`, pick `plugin:abstraction:mcp` and sign in. In a repository you have connected to Abstraction, start with `/abstraction:abstraction-onboarding`. To get skill and tool updates automatically, turn on auto-update for the marketplace under `/plugin` → Marketplaces; it is off by default. See the [MCP docs](https://docs.abstraction.dev/mcp) for the available tools and other clients.

## Requirements

An Abstraction account with at least one analysed workspace. [Getting started](https://docs.abstraction.dev/setup/getting-started) walks through signing in, creating a workspace and connecting a repository; [Checks](https://docs.abstraction.dev/code-review/checks) explains how checks grade pull requests.

## License

[Apache-2.0](LICENSE). Abstraction and the Abstraction logo are registered trademarks of Abstr AB; the license does not grant permission to use them.
