# Contributor instructions

## Development builds and final CI

Use Codex's workspace for development builds and tests. Keep intermediate work in one draft PR per deliverable, with reviewable commits. Run focused checks as you work and the full relevant suite on the combined change. Record results, skips and blockers. Use disposable local test services and no production credentials.

Run `make test`. In `web`, run `npm ci`, `npm test` and `npm run build`. Use `make test-e2e-install` and `make test-e2e` with the local test configuration for the browser suite.

When local validation passes and the change is ready for review, use one non-draft PR targeting `main`. Wait for the final GitHub check on the current commit before merging. A skipped draft job is not a passing validation. Update the PR if fixes are needed. Reserve manual Actions runs for deliberate verification. This changes validation timing only. Keep existing review, merge and release permissions.

Release branches retain their review checks. Pushes that publish images keep their own prerequisite tests. A manual check only runs tests. Never use a release or deployment as a development check.
