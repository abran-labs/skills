# GitHub Actions

## When to add one

Existing repo → only when the user asks. Don't add workflows as a side effect of other work.

New repo, or one being set up for its first release → add what fits as part of that work:

| Project | Add |
| --- | --- |
| Code with tests or a type check | `ci.yml`: the repo's own check and test commands on PRs and pushes to the integration branch |
| App or CLI with downloads for several systems | `release.yml`: builds every download, then tags and creates the Release |
| Published package | Release workflow only once releases are frequent; by hand is fine before that |
| Website | Preview or deploy only if the host doesn't already do it |
| Bot or service on a private server | No deploy workflow if it would mean opening the server to GitHub |
| Heavy builds in a private repo | Keep on the user's machine unless the user asks |

No tests → don't invent some just to have CI.

## Writing one

- Run the same commands people run locally. No logic that exists only in YAML.
- `permissions: contents: read` at the top; give a single job more only when it needs it.
- `timeout-minutes` on every job. For CI, `concurrency` with `cancel-in-progress: true`; never cancel a running release.
- Pin actions to a full commit SHA with the version in a comment. Look up the current one; don't write it from memory.
- Install from the lockfile (`--frozen-lockfile`, `--locked`).
- Never run PR code with secrets (`pull_request_target` + checkout of the PR).
- npm → trusted publishing (OIDC) instead of a stored token.

## Release workflow

- Trigger: `workflow_dispatch`, so nothing ships from a merge. The agent starts it when the user says release.
- Build from one exact commit, run the checks, then tag that commit and create the Release with the files and `SHA256SUMS`.
- Read the version from the version file. Never hard-code it in the workflow.
- Notes come from a file committed beforehand or a dispatch input.
- Test with a dry run that publishes nothing before the first real release.

## Cost

Standard runners are free in public repos. Private repos share a monthly allowance, and macOS costs about 10 times Linux per minute, so keep private CI on Linux unless the project needs otherwise.

## After adding or changing one

`gh run watch <id> --exit-status` until it passes. A workflow that has never run isn't done.
