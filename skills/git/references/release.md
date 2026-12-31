# Releases

Only when the user says ship/release. They decide when; you do the rest, including picking the number.

## What gets a version

| Project | On release |
| --- | --- |
| App, CLI, plugin, library | Tag + GitHub Release |
| Several packages in one repo | Tag `<name>-vX.Y.Z` + GitHub Release, per package |
| Game with its own update log | Tag matching the in-game version. No GitHub Release; players read the update log |
| Website, bot, service | No tag or version bump. `dev` step below if there is a `dev`, then the repo's deploy |

## Number

From the last released version:

- Fixes only → last number: `0.1.0` → `0.1.1`.
- New features or breaking changes → middle number: `0.2.0`.
- From `1.0.0` on, breaking changes → first number: `2.0.0`.
- Going to `1.0.0` is the user's call.
- Never released → the version already in the file.

## Steps

1. Read the repo's release docs and `.github/workflows`. If a workflow already tags, publishes or creates the Release, run it and skip those steps below.
2. Update every version file (`package.json`, `Cargo.toml`, `pyproject.toml`, `manifest.json`, install commands in READMEs). Run the checks.
3. Commit `chore(release): vX.Y.Z` and push, through a PR if the branch requires one.
4. Repo has `dev` → fast-forward the release branch, no PR:
   ```bash
   git fetch origin
   git push origin origin/dev:<main|master>
   ```
   Rejected as non-fast-forward → merge `main`/`master` into `dev`, then retry. Never squash `dev` into it or force-push.
5. Tag the released commit: `git tag vX.Y.Z <commit> && git push origin vX.Y.Z`.
6. Publish to the registry if it has one. Published versions can't be replaced.
7. `gh release create vX.Y.Z --verify-tag --title vX.Y.Z --notes-file <file>`, with build files attached if there are any.
8. Verify: `gh release view vX.Y.Z`, and install the released version somewhere clean when people install it.

## Notes

A few plain bullets on what changed for the people using it, from the commits since the last tag. Breaking changes first, with what to do about them. No commit hashes or internals.

## Never

- Move, reuse or delete a pushed version tag. Fix a bad release with a new version.
- Tag old versions retroactively.
