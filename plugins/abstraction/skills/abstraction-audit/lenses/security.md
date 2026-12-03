# Security boundaries

This is not a vulnerability audit. Hunting for bugs is the pull request
review's job, and a penetration test's. Here you find the codebase's entry
points and the mechanisms the team built to protect them, and propose checks
that every path goes through those mechanisms. The OWASP Top 10 is the
checklist for which mechanisms to look for. Run queries through `run_check` as
unsaved checks, and load `abstraction-aql` before writing one.

## 1. Map the entry points

- Count entry points by role: `functions().filterRole(Role.HTTPHandler,
  Role.RPCHandler, Role.GraphQL, Role.EventHandler, Role.CLICommand)`.
- Count them again another way: grep for route files, handler decorators,
  webhook and cron paths, queue consumers, and tools exposed to agents (MCP
  servers). **If the two counts differ, trust the grep.** Roles miss
  framework conventions. For example, a Next.js handler written as
  `export const GET = withAuth(async () => …)` is a lambda, not a function
  named `GET`.
- **Calls at module level have no caller in the analysis today.** In
  `export const GET = withAuth(handler)`, the call to `withAuth` is made by
  the module, so `withAuth.callers()` and `duringCallsTo` don't see it. Probe
  this before you build on it: compare the number of entry files among the
  wrapper's callers with the grep count. When they are missing, state the rule
  over imports instead (`routes.filterImports(wrapperModule)`). Say that this
  is weaker, because importing the wrapper isn't the same as using it on every
  handler. Use the call-based form for handlers declared as functions.

## 2. Find the mechanisms

For each category, look for the team's own mechanism. Use the rule list,
the docs, `ask`, the roles (`AuthCheck`, `Sanitizer`, `CryptoOperation`,
`HTTPClient`, `DatabaseWriter`, `Logger`) and the entity tags.

| OWASP | Mechanism to look for | Check shape |
|---|---|---|
| A01 Broken access control | The auth wrapper or middleware, permission checks, the tenant filter, admin or service-role clients that bypass row-level security | Every entry point is wrapped by the auth mechanism (obligation). Only an allow-list calls the bypassing client (gateway). |
| A02 Cryptographic failures | The module that seals secrets, crypto helpers, the secret store | Tables or fields holding tokens are read only through the accessor (gateway). Crypto primitives are called only from the wrapper (gateway). |
| A03 Injection | The query builder or data layer, the shell-exec wrapper, the HTML sanitizer | Raw SQL, process spawning and raw HTML rendering happen only in their layer (gateway). Deserialized input passes a sanitizer (obligation; the built-in *Entrypoint security* step). |
| A07 Authentication failures | The login, session and MFA path | Login and session handlers go through it (obligation). No logger or HTTP client takes a `password` or `auth_token` parameter (parameter-tag rule). |
| A08 Integrity failures | Webhook signature verification | Every webhook handler calls the verifier (obligation). Nothing parses or acts on the body before it (ordering, see below). |
| A09 Logging failures | The redacting logger | No logger takes a secret or personal-data parameter (the built-in *Secrets & PII* and *No secrets in logs* checks). Logging goes through the team's logger (gateway). Vendor forwarding goes through the redaction step (gateway). |
| A10 Server-side request forgery | The outbound HTTP client with an allow-list | `HTTPClient` functions are called only from the allowed modules (gateway). |

These checks prove that every path goes through the mechanism, not that the
mechanism is right. Whether the HTTP client validates its destinations, or
the sanitizer suits SQL, shell or HTML, is for the mechanism's own tests. Say
so whenever you report a mechanism as covered.

Skip A04 (insecure design: judgement), A05 (misconfiguration: config, not
code) and A06 (vulnerable components: a dependency scanner's job), and say
so.

**Look for ordering in each mechanism**: verify, then parse; authorise,
then read the body; claim the idempotency key, then settle it. The
[business lens](business.md#3-ordering-rules) has the forms that hold.

**Sensitive data: parameter tags first.** State the rule over who *takes* a
tagged parameter, not where a value flows; value-flow queries are
experimental ([why](../SKILL.md#ordering-yes-value-flow-sparingly)). A
rule that needs a broad value-flow query, such as "the tenant id comes only
from the session", is returned as a candidate with its landing *deferred:
needs value flow*. Measure the tags first: count the parameters carrying each tag in the
areas you map, and say how many, so the team can judge what a tag rule
covers. Free-text fields carry no tag; read what is sent to third parties.

## 3. Start from the built-in security checks

The built-in security suggestions (*Entrypoint security*, *Secrets & PII*,
*No secrets in logs*, *GDPR compliance*, *Security-sensitive function
review*) are starting points, not results. Where one's idea matches a
mechanism you found, rewrite it with the team's own wrapper, verifier or
logger, so it covers the entry points from your map. A generic version that
selects by role can pass over 7 entry points in a codebase with 1,300 and say
nothing about the rest. Compare its `checked` count with your map before
relying on it. Don't report on the built-ins themselves.

## 4. Return candidates

Return each mechanism worth a check as a candidate
([candidate.md](../candidate.md)), with:

- the OWASP category and the rule in one sentence, in the team's words when
  they wrote one;
- the mechanism, and how many entry points the check covers out of how many
  there are;
- the query exactly as you ran it, its verdict and its findings.

Before them, the entry points by kind, counted by role and by grep, and one
row per OWASP category with the mechanism found, or none.

**Entry points that skip the mechanism are not vulnerabilities until a person
has looked.** Many are public on purpose: a health check, a feed
authenticated by a token in its URL, a webhook that verifies its own
signature. List them separately, each with what you read and why it might be
deliberate. Ones the team confirms as public go into the check as an explicit,
commented allow-list.

Prefer AQL. If the team wants the mechanisms' own code reviewed, an agent
step gated by role (`auth_check`, `crypto_operation`, `sanitizer`) does that.
Propose it as one of their checks once the mechanisms are known, not as a
replacement for the structural checks.
