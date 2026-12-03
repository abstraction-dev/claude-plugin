# <picture><source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg"><img alt="Abstraction for Claude Code" src="assets/banner-light.svg" height="40"></picture>

This plugin connects Claude Code to [Abstraction](https://abstraction.dev) and teaches it to write AQL and code checks.

- **Abstraction MCP server.** Ask Astrid about your codebase, run AQL, manage checks and read pull request reviews. You sign in with your Abstraction account in the browser the first time a tool is used.
- **`abstraction-aql` skill.** Write and debug AQL, Abstraction's query language for code structure: select code by name, follow call graphs and data flow, and assert architectural rules.
- **`abstraction-checks` skill.** Turn an architectural rule into a check that runs on every pull request, validate it against your main branch, and commit it as an `.abstraction/checks/<topic>.abstrcheck.yaml` file.
- **`abstraction-audit` skill.** Looks at your codebase through one lens at a time: your wrappers around SDKs, your business invariants, your security mechanisms, your written rules and how each is enforced, and duplication and doc comments. It returns the rules worth a check, each tried against your main branch. It finds rules to hold, not bugs.
- **`abstraction-onboarding` skill.** Your first session with Abstraction on a repository. It runs the audit, turns the three to five rules that pay off most into checks proven against your code, agrees with you how each lands, and proposes them as a first check file.
- **`domain-mapper` agent.** The audit's business lens: finds your business core and proposes checks that keep its invariants' structure: who may change each piece of state, the guard every change passes, the order of check and write, and how well it is tested.
- **`security-mapper` agent.** The audit's security lens: maps your entry points and the security mechanisms that protect them, using the OWASP Top 10 as a checklist, and proposes checks that every path goes through them.
- **`intent-miner` agent.** The audit's written-rules lens: takes the rules in your instructions and docs and finds how each one is enforced today, and how that can miss.
- **`quality-scout` agent.** The audit's quality lens: measures duplication and doc-comment coverage, and proposes checks only where your code shows you already hold the line.

The four agents can't edit files. They keep Bash for searching, since some Claude Code builds have no Grep or Glob tools, and are told to run read-only commands only. Their shell commands go through your permission settings, like your own.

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
