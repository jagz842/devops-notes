# Pin GitHub Actions to commit SHAs

Added: 2026-12-01  
Topic: github-actions  
Status: to-review

## What I learned

Pin third-party actions to a full-length 40-character commit SHA instead of a version tag. A commit SHA identifies one exact snapshot of the action's code. A tag such as `@v4` is only a pointer, and the owner of the repository (or anyone who gains control of it) can move it to different code.

## The story (illustrative scenario)

> This is a made-up scenario to show the risk. It is not a record of a real incident.

A team's CI workflow has used `uses: some-org/setup-tool@v2` for a year, and nobody has touched it. One night an attacker steals a maintainer's token. They push a malicious commit to the action's repository and move the `v2` tag to point at it.

Nothing changes in the team's repository, and no pull request is opened. On the next run, the job downloads whatever `v2` now points to. That code runs on the runner with access to the job's `GITHUB_TOKEN` and any secrets the job can read.

If the workflow had used the full SHA of the reviewed commit, the tag move would have had no effect. The runner would still fetch the old code.

## Why it matters

| Reference | Example | Can the code change under you? |
| --- | --- | --- |
| Branch | `@main` | Yes. It changes on every push. |
| Tag | `@v4` | Yes. A tag can be moved or re-created, and `v4` normally moves with each release. |
| Full commit SHA | `@b4ffde65f4…bae11` | No. The SHA names one fixed commit. |

This follows the same reasoning as the [GitHub token permissions note](github-token-permissions.md). The job already holds a token, and the more third-party code runs in that job, the more it can reach.

## Example or commands

Replace the tag with the full SHA, and keep the human-readable version in a trailing comment:

```yaml
# Before: the tag can move
- uses: actions/checkout@v4

# After: immutable, with the version kept for readers
- uses: actions/checkout@b4ffde65f46336ab88eb53be808477a3936bae11 # v4.1.1
```

### Let Dependabot keep the pins current

Pinned SHAs go stale, so automate the updates. Add the `github-actions` ecosystem to `.github/dependabot.yml`:

```yaml
version: 2
updates:
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

Dependabot then opens pull requests that update both the SHA and the version comment, so each change can be reviewed like any other.

### Enforce it for the repository

Go to **Settings → Actions → General** and enable **Require actions to be pinned to a full-length commit SHA**. With this on, a workflow that references an action by tag or branch is blocked. This can also be set at the organization level.

## Verification

Not tested yet. The YAML above is taken from the learning source. I have not run it in a repository, and I have not confirmed the exact wording or location of the enforcement setting in the current GitHub UI.

## Gotchas and follow-up

- Use the **full 40-character** SHA. Short SHAs are not accepted.
- Take the SHA from the action's own repository. A commit from a fork can have the same-looking SHA but different code, so check that the commit belongs to the upstream repository.
- Pinning fixes the action's own code, but not what it downloads at run time. Some actions fetch binaries or other actions internally.
- Reusable workflows (`uses: org/repo/.github/workflows/x.yml@ref`) can be pinned the same way.
- The source also mentioned "workflow dependency lockfiles" as an enforcement option. I could not verify that, so check GitHub's docs before relying on it.
- [ ] Try it in a lab: pin `actions/checkout`, enable the enforcement setting, and confirm that an unpinned `@v4` reference fails.
- [ ] Add the `github-actions` ecosystem to Dependabot in a test repository and see what the pull request looks like.

## Sources and related notes

- Source: personal learning summary of GitHub's guidance on pinning actions (no URL recorded).
- [GitHub token permissions: the vault and the visitor's badge](github-token-permissions.md)
- [GitHub dependency graph and Dependabot](../security/github-dependency-security.md)
