# Cost-Bounded Claude PR Review

How to add paid Claude reviews to a repo with `claude-code-action` so cost stays predictable. Use only after the user has chosen Claude as the provider; the review stays advisory (see the solo-maintainer notes in `SKILL.md`).

> **Verify before use.** Action inputs, versions and the Anthropic federation setup change. Check the action's README and Anthropic's Console docs (`source-driven-development`) and note the date. This file reflects one working setup (2026-12). Identifiers below are placeholders.

## Review policy

- **One automatic review per PR**, on the cheaper model, when the PR is opened as non-draft or a draft is marked ready.
- **Every later review is manual**, started by adding `claude-review-sonnet` or `claude-review-opus` to a non-draft PR. The label picks the model. A step that runs only on `labeled` removes the label, so it can be added again for a follow-up.
- **Never review pushes.** Reviewing on every push with the larger model used up a $5 budget on two PRs. Batch fixes into one push, then ask for one follow-up review.

## Workflow shape (Tier A)

```yaml
on:
  pull_request:
    types: [opened, ready_for_review, labeled]   # never synchronize or reopened

permissions:
  contents: read
  pull-requests: write
  id-token: write

concurrency:
  group: claude-review-${{ github.event.pull_request.number }}
  cancel-in-progress: false   # a cancelled run still bills the tokens it used
```

Job `if:` conditions:

- Skip fork PRs (`github.event.pull_request.head.repo.full_name == github.repository`); they cannot mint OIDC tokens.
- Skip `github.actor == 'dependabot[bot]'`.
- Automatic path: `(opened or ready_for_review) and !draft`. `opened` also fires for drafts, so `!draft` is what keeps a draft from being reviewed.
- Manual path: `labeled` with a label named `claude-review-sonnet` or `claude-review-opus`, on a non-draft PR.
- Choose the model from the label. A final step, only on `labeled`, removes the label.

Action settings that matter:

| Setting | Value | Why |
|---|---|---|
| `--max-turns` | `25` | 15 hit the limit once a skill loaded. A Sonnet review takes 4 to 6 turns |
| Allowed tools | `mcp__github_inline_comment__create_inline_comment`, `Bash(gh pr comment:*)`, `Bash(gh pr diff:*)`, `Bash(gh pr view:*)` (add `Skill` if loading a skills plugin) | Least privilege; the review can only read the PR and comment |
| Prompt | Must say how to post | See below |

Prompt requirements: read `REVIEW.md` and follow it; start from `gh pr diff`; post each finding with the inline comment tool, then the summary with `gh pr comment`; state that **the final message is not shown to anyone**. Without that last line the review ends in the final message and nothing is posted.

Expected cost with this setup: roughly $0.08 to $0.13 per Sonnet review, $0.15 to $1.37 per Opus review. Prompt caching is automatic in Claude Code. The Batch API was considered and rejected: the savings were not worth the latency and complexity.

## Keyless auth (Tier C: account-level, done by the owner)

Use Anthropic Workload Identity Federation instead of a stored API key. The organization, service account, workspace and federation rule ids are passed as action inputs; they are identifiers, not secrets.

- Creating the federation rule in the Anthropic Console is account-level and the owner does it. Treat it as Tier C: the agent drafts the rule conditions, the user creates it.
- Match `repository_owner`, `repository_owner_id` and `repository`. **Do not add an `event_name=push` condition**: it made every `pull_request` run fail with a 401 at token exchange. The action hides the error, so the job fails in about a second with no model usage. The Console's auth history page shows the deny reason.

## Documentation to add (Tier A)

- `REVIEW.md`: only repo-specific guidance (focus areas, a skip list, output format). Point to `code-review-and-quality` and `AGENTS.md` instead of restating them; every line is read on every paid review.
- `CONTRIBUTING.md`, a "Claude Reviews" section: how reviews start, the labels, the cost, and "batch fixes into one push, then ask for one follow-up review".
- `AGENTS.md`: agents open PRs as drafts while still changing them, and never switch a PR between draft and ready to get more reviews.

## Traps

1. **Workflow changes apply only after merge.** The action skips itself on a PR whose workflow file differs from the default branch, so a green run on that PR proves nothing. Verify on the next PR after merge.
2. **Loading a skills plugin from a fork:** check out the fork (`ref: main`) into a directory such as `.review-plugins/<name>` and pass `--plugin-dir`. Do not use the action's marketplace/plugin inputs: a fork's `marketplace.json` may point at upstream and install that instead.
3. **SHA pinning conflicts with floating refs.** Following `main` or `@v1` conflicts with `sha_pinning_required`. Pin, or record the exception as a decision (`documentation-and-adrs`).
4. **Never a required check.** A review that is skipped (fork, draft, Dependabot) would block merges.
