---
description: "Stage 5 Deploy: prepare a release request for the release manager (the agent prepares, a human authorizes)"
argument-hint: "[version | change-ids]"
---

Prepare a release: $ARGUMENTS

The agent acts up to the production gate and does not pass it.

1. Collect merged changes since the last release tag (`git log <last-tag>..HEAD`, `gh pr list --state merged`),
   mapped to change ids, PRs and code-owner approvals.
2. Gather evidence: CI status on the release commit, latest eval suite result, staging deploy status.
   If staging hasn't been deployed and a staging deploy command/MCP tool exists, you may deploy to staging
   (the release-gate hook will ask for confirmation) and check health.
3. Draft a changelog (user-facing language) and write `release/requests/<version>.md` from
   `templates/release-request.md`. Leave **Authorization** empty.
4. Open a PR with the request, assigned to the release manager (`sdlc.config.json → owners.releaseManager`).
   Explain the production procedure: the release manager commits `release/approvals/<TICKET>.md` with an
   "Authorized by:" line, then the deploy runs with `RELEASE_TICKET=<TICKET>` (or via the protected GitHub
   `production` environment).
5. Do **not** attempt a production deploy yourself. If asked to, explain the gate.
