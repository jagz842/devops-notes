# GitHub stacked pull requests: ship a dependent feature in reviewable layers

Added: 2026-11-30
Topic: Git
Status: to-review

## What I learned

A GitHub stacked pull request (PR) is an ordered chain of dependent PRs in one repository. Each PR targets the branch of the PR below it, so a feature can be split into small, focused review units instead of one large PR.

For example, this illustrative stack has `main` as its trunk:

```text
main <- #586 database schema <- #587 data model <- #596 API <- #603 UI
```

The upper PRs depend on code that has not yet landed on `main`. For instance, the API in `#596` may require a model added by `#587`; branching the API directly from `main` would make its code incomplete or its tests fail.

GitHub recognizes the relationship when each PR targets the branch below it and the PRs are linked as a stack. Reviewers then see the incremental diff for each layer rather than all prior changes again. This keeps review scope small while work can continue above an unmerged foundation.

> **Illustrative scenario:** PR numbers and feature layers in this note are examples, not a record of an actual incident.

## Why it matters

Stacking is useful when a feature has a natural dependency order, such as schema → model → API → user interface. It avoids two unhelpful choices:

| Approach | Drawback |
| --- | --- |
| Put everything in one PR | Review becomes large, slow, and harder to reason about. |
| Create independent PRs from `main` | Branches may duplicate work, conflict, or lack prerequisites from lower layers. |
| Use a stack | Each layer has an isolated diff and can be reviewed independently while retaining its dependency. |

GitHub evaluates stack PRs against the trunk's protection rules, even though an upper PR directly targets another feature branch. A stack must have a linear history before it can merge.

## Create a stack

GitHub's `gh stack` extension can manage the local branch order, rebase affected branches, push them, and create/link the PRs. A typical workflow is:

```bash
# Requires GitHub CLI 2.90.0+ and Git 2.20+.
gh extension install github/gh-stack
gh stack init add-schema

# Make and commit the schema change.
gh stack add add-model
# Make and commit the model change.
gh stack add add-api
# Make and commit the API change.

gh stack submit
gh stack view
```

The same relationship can be created in the GitHub web interface: create the bottom PR against `main`, make the next PR target the bottom PR's head branch, and link it with **Create stack**. Repeat for each layer. All branches must be in the same repository; cross-fork stacks are unsupported.

## Merging and retargeting

With a managed stack, GitHub merges only bottom-up. A merge can include one PR or a contiguous group starting at the lowest unmerged layer:

| Action in the example | Result |
| --- | --- |
| Merge `#586` only | The schema lands; GitHub rebases/retargets the remaining stack as needed. |
| Merge through `#596` | `#586`, `#587`, and `#596` land in order; `#603` becomes the next remaining layer on the updated trunk. |
| Merge `#603` | All unmerged PRs below it must be approved, passing, and linear; the remaining full stack lands atomically. |

This makes it possible to ship approved lower layers without waiting for a blocked UI layer. GitHub can also show **Rebase stack** when a lower change or a trunk update makes the chain non-linear.

An ordinary chain of dependent PRs is not necessarily a managed stack. It can still be merged bottom-up, but after a lower PR merges the author may need to manually change the next PR's base branch, rebase it onto `main`, and push the updated branch.

If a regular PR's base must be changed, use the base-branch control in the PR header (the interface may display a pencil icon rather than an **Edit** label). The PR author and people with sufficient repository permission can change it. With write access, a CLI fallback is:

```bash
gh pr edit 587 --base main
```

If an expected control is missing, first check whether GitHub already retargeted the PR after the old base branch was deleted, then check repository permissions.

## How to review a stack

Review from the bottom layer upward: `1/4 → 2/4 → 3/4 → 4/4`.

1. Review the foundation first. A change requested in `#586` can invalidate assumptions in every PR above it.
2. Review each incremental diff against its direct parent. This reveals the layer's isolated purpose and avoids repeatedly reviewing lower-layer code.
3. If the bottom layer needs a major architectural rewrite, pause review of upper layers until it has been updated and the stack rebased. For minor feedback, it is usually practical to complete one review pass across the stack.
4. When responding to feedback on a lower layer, make the fix on the branch that owns it, then rebase the branches above it so they inherit the update.

## Verification

I did not create a test stack for this note. The behavior and CLI workflow were checked against GitHub's documentation on 2026-11-30; exact UI labels can change.

## Gotchas and follow-up

- A mid-stack PR cannot merge by itself: all unmerged PRs below it merge with it.
- Required reviews, checks, CODEOWNERS, and deployments are evaluated against the stack's trunk.
- Closing a PR in the middle of a stack blocks the PRs above it from merging; restructure or dissolve the open portion of the stack first.
- [ ] Create a four-layer practice stack and review its incremental diffs.
- [ ] Practice correcting a lower branch, rebasing the stack, and merging a contiguous lower group.

## Sources and related notes

- [GitHub Docs: Stacked pull requests](https://docs.github.com/en/pull-requests/reference/stacked-pull-requests)
- [GitHub Docs: Creating stacked pull requests](https://docs.github.com/en/pull-requests/how-tos/create-pull-requests/creating-stacked-pull-requests)
- [GitHub Docs: Merging stacked pull requests](https://docs.github.com/en/pull-requests/how-tos/merge-and-close-pull-requests/merging-stacked-pull-requests)
- [GitHub Docs: Reviewing stacked pull requests](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/reviewing-stacked-pull-requests)
- [Git hooks](git-hooks.md)
