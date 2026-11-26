---
name: hotfix
description: Emergency production fix. Diagnoses the issue, reverts or applies a targeted fix, validates, and redeploys.
disable-model-invocation: true
argument-hint: "\"description of the issue\""
---

Emergency fix for a production issue on Maria's portfolio.

Issue description: $ARGUMENTS

## Workflow

### 1. Diagnose (deploy-manager)
Use the deploy-manager agent to:
- Check the last 5 runs: `gh run list --limit=5`
- Check Pages status: `gh api repos/{owner}/{repo}/pages --jq '.status'`
- Find the latest merge on main: `git log main --oneline -5`
- Decide whether the latest release caused the issue

### 2. Assess Severity
- **Site down, styles missing, or nav broken** → Step 3a (revert)
- **Content error or minor visual bug** → Step 3b (targeted fix)

If `experience.html` is exposed (plaintext content, missing `noindex`, password leaked), treat it as critical. Revert first, then tell Maria so she can rotate the password.

### 3a. Immediate Revert
Use the deploy-manager agent to:
- `git revert <commit-hash>` on `main`
- Push so Pages redeploys
- Watch it: `gh run list --limit=1`

Use the qa-tester agent to confirm the reverted site passes HTML validation and the issue is gone.

### 3b. Targeted Fix
Use the frontend-dev or content-editor agent to:
- Apply the smallest possible fix on a `fix/` branch off `development`

Use the qa-tester agent to confirm the fix adds no new issues.

Use the deploy-manager agent to:
- Commit, push, and open a PR into `development`
- After it merges, open a release PR into `main`
- Merge and confirm the deploy succeeds

### 4. Short Report
- What broke and why
- Which commit caused it
- What was done (revert or fix)
- Current production status
- One preventive step, such as a new CI check

## Important
- Never force-push `main`. Revert with a new commit.
- Revert first, investigate after.
- Confirm the deploy succeeded before closing.
- Ask Maria before pushing or merging.
