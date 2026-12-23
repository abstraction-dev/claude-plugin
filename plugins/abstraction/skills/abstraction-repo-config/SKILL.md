---
name: abstraction-repo-config
description: Choose what Abstraction analyzes and reviews in a repository by writing its .abstraction/config.yaml — skip example projects, vendored copies and test corpora, keep docs searchable without analyzing them, and leave generated code and fixtures out of pull request reviews. Use when someone asks Abstraction to ignore, skip or exclude a folder or file, when a workspace lists packages that shouldn't be there, or when reviews report findings on generated, vendored or fixture code.
---

# Abstraction repository config

`.abstraction/config.yaml` at the repository root decides which files
Abstraction reads, which it analyzes, and which changes pull request reviews
look at. It is part of the code: it changes in a pull request like any other
file, and every workspace tracking the repository follows it. Abstraction
reads only the one at the root.

## The format

```yaml
version: 1

rules:
  - path: "examples/**"
    treat: ignore
  - path: "docs/**"
    treat: index
  - path: "api/gen/**"
    review: ignore
```

- **`version`** is `1`. **`rules`** is a list. Each rule has a **`path`** and
  at least one of **`treat`** and **`review`**, and no other keys.
- **`treat`** is what the analysis does with matching files:
  - `ignore`: never reads them;
  - `index`: keeps them searchable, but doesn't analyze their code;
  - `analyze`: full analysis, which is also what unmatched files get.
- **`review: ignore`**, its only value, leaves changes to matching files out
  of every pull request review, so checks report no findings on them. The
  changes still show on the review's Changes page. A pull request that only
  changes such files isn't reviewed. A renamed file is left out only when
  both its old and new paths match.
- **The last matching rule wins**, as in `.gitignore`, and `treat` and
  `review` are decided separately. A rule on a folder applies to everything
  in it, and a later rule can bring back a folder inside it. There is no `!`.
- **Patterns** are relative to the root, use `/`, and can't start or end with
  one. A pattern without `/` matches a file or folder name at any depth
  (`fixtures`, `*.min.js`). A pattern with `/` matches the whole path from the
  root: `docs/*.md` matches `docs/intro.md` but not `docs/guides/setup.md`.
  `*` stays within one name, `**` spans any number of folders, and `?`,
  `[a-z]` and `{a,b}` work as in shell globs. Quote every pattern.
- **Built-in defaults come first**: folders whose names start with a dot are
  indexed; `testdata`, `vendor` and `node_modules` folders and lock files are
  ignored; indexed files over 256 KB are skipped. Don't repeat them. A rule
  of yours can undo one, such as `testdata` set to `analyze` when it holds
  code to analyze.

## Ignore, index or leave out of reviews

Ignoring or indexing a folder takes its code out of Abstraction's model of
the repository. A call into it from the rest of the code then leads nowhere,
so checks and reviews can't follow it. That is right for code nothing else
calls and wrong for code the rest depends on.

| What the folder holds | Rule |
|---|---|
| Example projects, sample apps, benchmark or test corpora, a copy of another project: code nothing outside the folder calls or imports | `treat: ignore`, or `treat: index` to keep it searchable |
| Generated code nothing outside the folder calls | `treat: index` |
| Generated code the rest of the code calls: API clients, protobuf stubs, ORM models | Leave it analyzed; `review: ignore` |
| Fixtures and snapshots | `review: ignore` |

Files that aren't code, such as docs, specs and data, need no rule: they are
searchable already, nothing in them is analyzed, and indexed files over
256 KB are skipped. A `treat: index` rule on a folder without code changes
nothing.

Abstraction finds packages only in analyzed folders, by their manifest
(`go.mod`, `package.json`, `pyproject.toml` and the like). To stop an example
project showing up as a package, ignore or index its folder.

## Writing it

1. **Read what is there.** Read `.abstraction/config.yaml` if the repository
   has one, and extend it rather than starting over. If it has none,
   Abstraction may have suggested one after its first analysis; it is in the
   app, under the workspace's settings → **Repositories** → **Repository
   config**, which you can't read. Ask whether the user wants to start from
   it.
2. **Find the folders**, from the request or by looking:
   - `list_workspaces`: packages in its `Packages` rows that are examples,
     fixtures or vendored copies;
   - generated files: a header such as `Code generated … DO NOT EDIT.` or
     `@generated`, or names such as `*.pb.go`, `*_pb2.py`, `*.generated.ts`
     and `*.min.js`;
   - folders named `examples`, `fixtures`, `__snapshots__` or `third_party`.
3. **Check what reaches each folder** you would ignore or index. Grep for
   imports of its path, or probe the callers of its functions with AQL, and
   leave out calls from inside the folder. If code outside it reaches in,
   leave the folder analyzed and give it `review: ignore` instead, or ask.
4. **Check the team's checks.** Search the `.abstraction/checks/` files and
   `list_checks` for the folder. A check that names code in it loses that
   code once the folder is ignored or indexed; say which checks, and ask
   before going ahead.
5. **Write the file and check it yourself.** Nothing reports a mistake in it
   to you or the user. A rule with a wrong value or a bad pattern is skipped,
   an unknown key in a rule is ignored, and invalid YAML drops every rule.
   Walk a few real paths through the rules, defaults included, and confirm
   the rule that wins for each.
6. **Ask before opening the pull request.** Its own review already follows
   the new config. The tracked branch follows it once it is merged and
   analyzed again; after that, `list_workspaces` no longer lists the
   packages you ignored.

## Reporting back

1. **The rules**, each with the folder, what it holds, and why it is ignored,
   indexed or left out of reviews.
2. **Folders left analyzed**, and what reaches into them.
3. **Checks the change affects**, from step 4.
4. **When it applies**: in the pull request's own review at once, and on the
   tracked branch after merge and the next analysis.
