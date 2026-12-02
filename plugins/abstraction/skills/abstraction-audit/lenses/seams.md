# Seams

Most teams wrap the SDKs and runtime capabilities they depend on: one module
talks to the payment provider, one logs, one reads configuration, one starts
processes. The rule "only the wrapper touches this" is rarely written down,
but the team relies on it, and a check for it is one teams accept at once.
Finding seams needs no documentation: a few AQL probes show who uses each
dependency. Run them through `run_check` as unsaved checks.

## 1. List the candidates

- **Dependencies that stand for a capability**: payment, LLM and cloud SDKs,
  database and queue clients, loggers, HTTP clients, email and SMS providers,
  feature-flag and analytics clients. Read them from the manifest
  (`package.json`, `go.mod`, `pyproject.toml`) or list them:
  `assertEmpty(packages().filterPkgCategory(PkgCategory.Deps))`. Skip build
  tools, test libraries, UI kits and type packages.
- **Runtime capabilities without a package**: environment variables,
  processes, the file system, the clock, raw `fetch`. In Go these are standard
  library packages (`os`, `os/exec`, `net/http`, `time`); in other languages,
  look for the team's own wrapper by name (`config`, `env`, `logger`, `http`)
  and work from there.

## 2. See who uses each one

Count the files that use the dependency, tests excluded, and look at how they
group:

- **TypeScript and JavaScript: use imports.** Calls overcount there, because
  a method call on a receiver of unknown type can resolve by name to a
  dependency's declaration.
  ```typescript
  assertEmpty(files().filterImports("stripe").setTestVisibility(TestVisibility.Exclude))
  ```
- **Go, Java and Python: use calls**, which resolve precisely:
  ```typescript
  assertEmpty(functions().filterInPackageWithName("github.com/stripe/stripe-go*")
      .callers().filterPkgCategory(PkgCategory.Main)
      .setTestVisibility(TestVisibility.Exclude).parentFiles())
  ```

Compare the count with a grep for the import, to be sure the probe matched.

## 3. Read the shape

| What you see | What it means |
|---|---|
| Almost every user in one directory or module, a few elsewhere | A seam with strays. The strays are the candidates to discuss: violations, or exceptions to name. |
| Every user in one directory | A seam that already holds. Propose the check anyway, so it keeps holding, and say it passes today. |
| Users spread across the codebase | Not a seam. Skip it, unless the team's docs say it should be one. |
| Only type imports outside the wrapper | Usually fine; types carry no behaviour. State the rule over value imports or calls. |

Open the wrapper and two or three strays before proposing anything. A stray
can be a second wrapper the team keeps on purpose (one client per region, a
test double in production code).

## 4. Return candidates

Return each seam worth a check as a candidate ([candidate.md](../candidate.md)),
with:

- the rule in one sentence: "only `src/billing/stripe/**` imports `stripe`",
  marked *inferred* unless the team wrote it down;
- the wrapper, and the strays with their files;
- the query, as you ran it:
  ```typescript
  let wrapper = files().filterName("src/billing/stripe/**")
  assertNotEmpty(wrapper)
  // Only the billing adapter talks to Stripe; everything else goes through it.
  assertSubset(files().filterImports("stripe").setTestVisibility(TestVisibility.Exclude), wrapper)
  ```
- whether it passes today, and, if not, which landing option fits the strays.

Rank seams by what goes wrong when one is bypassed: money and secrets first
(payments, credentials, LLM spend), then observability and configuration
(logging, environment, metrics), then the rest.
