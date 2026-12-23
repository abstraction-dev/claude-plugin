---
name: abstraction-pr-review
description: Get Abstraction's review of your change and iterate on it — pre-review a pushed branch before opening a pull request, or review a pull request, then fix the findings, mark the ones you leave, review again, and save the team knowledge the review lacked as insights. Use when asked to review a branch or PR with Abstraction, to check a change before opening a PR, or to address Abstraction's review findings.
---

# Abstraction PR review

Abstraction reviews a change against the whole analysed codebase: it ranks the
issues it finds, says which functions the change reaches, and runs the
workspace's checks. Four tools drive it, and two keep what it learns:

| Tool | Use |
|---|---|
| `request_pr_review` | Start a review of a PR (`pr_url`) or a branch (`repository` + `branch`, optional `base_branch`, `title` and `description`). |
| `get_pr_review` | Read a review, or follow one still running. |
| `update_pr_review_issues` | Update a review's issues: mark them fixed, invalid, won't fix or a duplicate, or reopen one. |
| `confirm_pr_review` | Start a review held for confirmation, once the user agrees. See [Held reviews](#held-reviews). |
| `list_insights` | Find the workspace's insights, the notes every review reads about the code they name: by `path` or `query`. |
| `add_insight` | Save an insight on the code it is about. |

The first two take the same target. `repository` is `owner/name` or the GitHub URL;
read it from the `origin` remote.

## The loop

1. **Push the branch.** The review reads GitHub, not the working tree: commits
   that aren't pushed aren't reviewed.
2. **Request the review.** Before a PR exists, name the branch, with the
   title and description you would give its PR:

   ```json
   {"repository": "acme/api", "branch": "fix-retry-loop",
    "title": "Stop the upload retry loop",
    "description": "Uploads retried forever on a 503; cap them at five attempts."}
   ```

   That is a **pre-review**: it is yours alone (`pre_review: true`), and none of
   its findings reach GitHub. The review reads the title and description as it
   reads a PR's, to judge what the change sets out to do, so a pre-review given
   them finds what the PR's review would. Re-reviews keep them; pass new ones
   when the change's purpose moves. When the branch already has an open PR, the
   same call reviews the PR on its own title and description instead, and the
   entry carries its `pr_number`.
3. **Wait for it.** By default the call holds until the review finishes,
   sending its progress ("Reviewing functions (34/77)") as it runs, and answers
   with the findings. A review takes minutes.
4. **Mark what you will not fix.** See [Updating issues](#updating-issues): a
   re-run skips what you marked invalid, won't fix or a duplicate, and checks
   what you marked fixed.
5. **Fix and push again.** The push re-reviews the change by itself: don't
   request again, follow the run with `get_pr_review` and repeat from step 4.
   A re-run updates the same review: `new` marks the findings this run first
   reported, and `resolved_since_last_run` lists the ones your fixes made go
   away.
6. **Save what the code couldn't tell the review.** Once the loop ends, and only
   if you marked issues invalid or won't fix, see whether they rest on knowledge
   from outside the code: see [Adding missing context](#adding-missing-context).
7. **Open the PR** when the review is clean enough. The pre-review becomes the
   PR's review: every finding stays the PR's own, with its discussion and
   verdict. The open ones are posted on GitHub with its first review; the ones
   you dismissed or fixed stay settled and are not posted. That first review
   picks up from your last pre-review run: it reviews only what changed since,
   unless the PR's title and description now say something the pre-review's
   did not.

## Waiting

`wait` defaults to true and holds the call for up to 3 minutes
(`wait_seconds` shortens it). A wait that runs out answers with the review
still `in_progress`, its `progress` headline and percentage, and a message
saying so. The review keeps running: call `get_pr_review` with the same target
to pick it up again. Cancelling the call stops the wait, never the review.

The wait is short because a claude.ai connector cuts a tool call off at four
minutes, without an error, and the caller then waits minutes more for nothing.
A review that takes longer needs a second `get_pr_review`.

With `wait: false`, `request_pr_review` answers as soon as the review starts.

## Reading the result

Each workspace reviewing the repository answers with one entry:

- `in_progress` / `progress` — still running, and how far it is.
- `verdict`, `summary`, `impact` — the outcome and the change's reach.
- `issues` — every finding, each with its `state`, `verdict`, `severity`,
  `file_path`, lines and the `issue_id` to rule by. The `ACTIVE` ones come
  first, ranked and with the reviewer's `function_review` write-up; then the
  `RESOLVED` ones, with the `resolution` or `verdict_reason` that closed them.
  Pass `states: ["ACTIVE"]` to list only what is left to fix, or filter by
  `verdicts`. Fix by severity, highest first.
- `checks` — each check's verdict and summary.
- `awaiting_confirmation: true` — the review is held and runs nothing until
  confirmed; see [Held reviews](#held-reviews).
- `stale: true` — commits were pushed after the reviewed head, and their
  re-review hasn't started yet; call `get_pr_review` again. Request again only
  when none starts, which means the workspace doesn't review pushes.

`deferred: true` means the review waits for the new head to be indexed first;
call `get_pr_review` later. On a PR that was pre-reviewed, the findings are the
PR's own, the pre-review's included. A PR that opened before pre-review
findings stayed live may also have findings its pre-review froze; pass
`include_pre_review: true` to list those in `pre_review_findings`.

## Held reviews

A review that changes more functions than the organization's review function
cap is held: its entry has `awaiting_confirmation: true`, no verdict, and a
`hold` with the changed `functions`, the `cap` and the `run_id`. It is not
running and won't start by itself: the wait doesn't hold on it, and
requesting it again doesn't start it.

1. **Ask the user.** Tell them how many functions changed (`hold.functions`),
   the cap (`hold.cap`) and the review's `url`, and ask whether to run the
   full review. You may add, in one sentence, that splitting the change into
   smaller PRs would keep each under the cap.
2. **Confirm only on a yes.** Then call `confirm_pr_review` with the entry's
   `report_id` and `hold.run_id`, and follow the review with `get_pr_review`
   as usual. Never confirm on your own judgement, even when the user asked for
   the review earlier: confirming spends the organization's money.
3. **On a no, stop.** Don't request the review again; the next push asks
   again.

When the response's `message` says you can't confirm, pass that on: an editor
or admin of the workspace has to. When `confirm_pr_review` is refused, because
the review no longer waits, the PR is closed, a usage limit blocks it or you
aren't an editor, give the user its message as it is.

## Updating issues

`update_pr_review_issues` takes the entry's `report_id` and a list of
updates, each naming an issue by its `issue_id` and giving it a verdict:

```json
{
  "report_id": 1234,
  "updates": [
    {"issue_id": 4211, "verdict": "fixed"},
    {"issue_id": 4212, "verdict": "invalid", "reason": "The caller holds mu, see line 40."},
    {"issue_id": 4213, "verdict": "duplicate", "duplicate_of": 4211}
  ]
}
```

| Verdict | Use | Needs |
|---|---|---|
| `fixed` | You fixed it. The re-run checks the claim and reopens the issue if it still stands. | |
| `invalid` | The issue is wrong. | `reason` |
| `wont_fix` | Real, but deliberately left. | `reason` |
| `duplicate` | The same problem as another issue of the review. | `duplicate_of` |
| `open` | Reopen an issue marked before. | |

The updates land together or not at all; a refused one names the issue and
nothing is updated. Your verdicts are your agent's: a person's later verdict
overrules them. On a PR the issue's GitHub thread is resolved or reopened to
match; updates to a pre-review never reach GitHub. Issues in
`pre_review_findings` are frozen and can't be updated. Updating takes an
editor or admin of the review's workspace.

## Adding missing context

Some findings are dismissed because of something no one could read in the code:
how a vendor behaves, how the service is deployed, a trade-off the team chose.
Saved as an insight, that knowledge reaches every later review of the code it
covers, your teammates' included. Do this once, when the loop is over. With no
invalid or won't-fix verdicts there is nothing to do.

1. **Infer the missing knowledge.** Read the reasons back with `get_pr_review`
   and `verdicts: ["invalid", "wont_fix"]`. Check what each says about the code
   first: a reason can be wrong, and then the finding may stand, so tell your
   user instead of building on it. For the rest, ask what the review would have
   had to know that the code doesn't say. Often the answer is nothing, and you
   save nothing: the reason is in the code, even in code the review didn't read;
   it concerns only this change; or the review misread what it was shown.
   "Deliberate" alone doesn't settle it: a decision that also holds for the next
   change counts, a choice that kept this one small doesn't.
2. **Raise it to the domain.** State the fact behind the reason, not the reason:
   it should help with findings unlike this one, and still be true after the
   function is rewritten. Findings that share a fact share one insight. Go only
   as far as the reason supports: reviews stop reporting what an insight says is
   accepted, so one that claims too much hides real bugs.
3. **Look at what is there.** Call `list_insights` with the folder of the code
   as `path`, and again with the fact as `query` alone, since it may be saved on
   other code. Pass the review entry's `workspace` to every insight tool. Read
   the close ones with `get_insight`. Save only what they leave out, or nothing.
   If one already says it and the review still raised the finding, tell your
   user which.
4. **Confirm, then save.** You inferred the fact, so ask your user whether it is
   true, about all of them at once: the insight you would save and the findings
   behind it. Save what they confirm with `add_insight`.

Say a review flags a webhook handler for not retrying a failed write, and you
dismiss it because the payment provider sends the event again:

| | Insight |
|---|---|
| Too narrow | "`handleInvoicePaid` doesn't need a retry." |
| Documents the code | "`handleInvoicePaid` returns a 500 when the write fails." |
| Claims too much | "Billing code doesn't need retries." |
| Right | "The payment provider resends a webhook for three days until we answer 200, so webhook handlers fail fast instead of retrying." |

```json
{
  "workspace": "acme",
  "name": "The payment provider resends failed webhooks",
  "summary": "The provider resends a webhook for three days until it gets a 200, so handlers fail fast instead of retrying.",
  "body": "The payment provider resends every webhook for three days until we answer 200. Handlers therefore return an error on a failed write and leave the retry to the provider. This covers incoming webhooks only: calls we make to the provider are not resent by anyone.",
  "label": "external",
  "code": [{"path": "billing/webhooks"}]
}
```

- `body`: the fact, why it holds, and where it stops holding. Leave out what
  the code, a comment or a prompt already states, even as background: an insight
  complements the code and never documents it.
- `label`: `external` for a vendor or library, `company` for how the
  organisation works or runs things, `convention` for a rule the team follows,
  `caveats` for a known limit.
- `code`: the folder of the domain the fact covers, which names the package
  rooted at it, or else its module; a Go module is one folder, without its
  subfolders. Give one entry per folder when the domain spans several. Name a
  file or `symbol` only when the fact is about nothing wider.
  Every review of the code you name reads the insight.

Insights attach to the code the workspace has analysed, usually its default
branch, so code only this change adds can't be named, or given as `path`, until
it merges: use the existing folder around it. Adding one takes an editor or
admin of the workspace.
