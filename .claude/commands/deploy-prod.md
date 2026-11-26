---
name: deploy-prod
description: Deploy development to production (main branch). Runs pre-flight checks then creates a release PR.
disable-model-invocation: true
---

Deploy `development` to production (`main` branch).

## Pre-flight Checklist

Before proceeding, verify ALL of the following:

1. **Staging is clean**: The latest `development` deployment to staging has been reviewed and approved
2. **QA passed**: Run the qa-tester agent and confirm PASS status
3. **Design reviewed**: Confirm the design-reviewer agent has signed off on visual quality
4. **Content reviewed**: Confirm the content-editor agent has signed off on copy and SEO
5. **No open critical issues**: Check for any blocking PRs or issues

## Deployment Steps

1. Ensure `development` is up to date: `git checkout development && git pull origin development`
2. Create a release PR from `development` to `main`:
   ```
   gh pr create --base main --head development --title "release: [description]" --body "## Release Notes\n- [list changes]"
   ```
3. Wait for PR validation workflow to complete
4. Merge the PR (merge commit, not squash): `gh pr merge [PR-NUMBER] --merge`
5. Monitor the production deployment workflow: `gh run list --workflow=deploy-prod.yml --limit=1`
6. Verify the live site is working correctly
7. Report deployment status with the production URL

## Rollback

If the production site has issues after deployment:
1. Identify the problematic commit
2. Create a revert: `git revert <commit-hash>`
3. Push to main to trigger an immediate redeployment
4. Investigate and fix on the `development` branch

**NEVER force-push to main.**
