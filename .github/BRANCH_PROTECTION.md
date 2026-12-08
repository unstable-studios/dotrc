# Branch Protection Rules

`main` is protected by rulesets, not classic branch protection rules:

- The org's `Main` ruleset requires a pull request.
- This repo's "CI gate" ruleset requires the `ci-gate` check from `ci.yml`, with no bypass. `ci-gate` passes only when the Rust matrix, TypeScript, both lints and commitlint (PR title and commits) passed, and on a release PR the release check too.
- Release Please is automated on push to `main` and is not a PR status check.

## What This Enforces

- All commits follow conventional format (feat, fix, docs, chore, etc.)
- All tests pass before merge
- Release Please PR can merge (version bump + changelog ready)

## Release Workflow With These Rules

1. Developer makes commits with `feat:`, `fix:`, `docs:` prefixes
2. Opens PR with title matching the format (auto-checked)
3. CI runs tests
4. Validates PR title format
5. If all pass, PR can be merged
6. Release Please detects the merge, opens a **release PR** with version bump + changelog
7. Merge the release PR
8. GitHub creates release + tag
9. Build artifacts attach to release

## Notes

- Rulesets are repository and org settings; they can't be committed to the repo
- Recommended scopes: `repo`, `infra`, `core`, `wasm`, `server`, `worker`, `web`, `sdk`, `docs`
- Scope is optional per commitlint config (e.g., `docs: update readme` is valid)
