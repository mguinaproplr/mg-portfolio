---
name: deploy-development
description: Merge the current feature branch into development. Validates with qa-tester, then creates a PR targeting the development branch.
disable-model-invocation: true
---

Deploy the current feature branch to the `development` branch.

## Steps

1. Verify you are on a feature branch (not `development` or `main`): `git branch --show-current`
2. Pull latest changes from origin
3. Run the QA tester agent's full test suite to validate the build
4. If all checks pass, push the feature branch and create a PR targeting `development`
5. Report the PR URL and test results

## If Checks Fail

Stop deployment and report the failures. Do not create the PR with known Critical or High severity issues. List the issues and recommend which agent should fix them (frontend-dev, content-editor, etc.).
