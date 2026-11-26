---
name: gh-pages-deploy
description: Deployment steps for Maria's portfolio on GitHub Pages with three-tier branching (feature to development to main). Covers setup, GitHub Actions workflows, daily flow, release, and troubleshooting.
---

# GitHub Pages Deployment: Maria's Portfolio

The site is static: pure HTML, CSS, and JavaScript. No build step, no `package.json`, no npm install. CI validates the files and publishes them as they are.

> **Host details are not fixed here.** The repo is `<owner>/maria-portfolio`. The live URL, custom domain, and which branch publishes are set in the repo's Pages settings. Read them with `gh api repos/{owner}/{repo}/pages` before assuming anything. Because the site may be served from a sub-path, all links stay page-relative (`css/styles.css`, never `/css/styles.css`).

## Flow

```
feature/*  fix/*  content/*  design/*
        │  PR (squash)
        ▼
   development   ← staging and QA
        │  PR (merge commit)
        ▼
      main       ← production
```

## One-Time Setup

### 1. Enable Pages

Settings, Pages, Source: GitHub Actions. Or:

```bash
gh api repos/{owner}/{repo}/pages -X POST -f build_type=workflow
```

### 2. Branch protection

```bash
for b in main development; do
  gh api repos/{owner}/{repo}/branches/$b/protection -X PUT \
    -f required_status_checks='{"strict":true,"contexts":["validate"]}' \
    -f required_pull_request_reviews='{"required_approving_review_count":0}' \
    -F enforce_admins=false \
    -f restrictions=null
done
```

Review count is 0 because Maria is the sole maintainer. Raise it if that changes. Branch protection can be set in the GitHub UI instead.

### 3. Custom domain (only if Maria chooses one)

Add a `CNAME` file at the repo root with the domain, then set DNS. This is optional and depends on a decision Maria has not made yet. Do not add a `CNAME` on your own.

## Workflow Files

### `.github/workflows/pr-validation.yml`

```yaml
name: PR Validation

on:
  pull_request:
    branches: [development, main]

jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Validate HTML
        run: npx --yes html-validate "*.html"

      - name: Images over the 3 MB cap
        run: |
          big=$(find assets -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" -o -name "*.webp" \) -size +3M 2>/dev/null)
          if [ -n "$big" ]; then echo "::error::Over 3 MB:"; echo "$big"; exit 1; fi
          adv=$(find assets -type f \( -name "*.png" -o -name "*.jpg" -o -name "*.jpeg" -o -name "*.webp" \) -size +500k 2>/dev/null)
          if [ -n "$adv" ]; then echo "::warning::Over 500 KB (advisory):"; echo "$adv"; fi

      - name: Title and description on every page
        run: |
          fail=0
          for f in *.html; do
            grep -q '<title>' "$f" || { echo "::error file=$f::Missing title"; fail=1; }
            grep -q 'meta name="description"' "$f" || { echo "::error file=$f::Missing description"; fail=1; }
          done
          exit $fail

      - name: Alt text
        run: |
          miss=$(grep -rn '<img' --include="*.html" . | grep -v 'alt=')
          if [ -n "$miss" ]; then echo "::error::Missing alt:"; echo "$miss"; exit 1; fi

      - name: No root-absolute paths
        run: |
          bad=$(grep -rnE '(href|src|data-include)="/[^/]' --include="*.html" . || true)
          if [ -n "$bad" ]; then echo "::error::Root-absolute paths:"; echo "$bad"; exit 1; fi

      - name: Experience page stays noindex
        run: grep -q 'noindex' experience.html
```

### `.github/workflows/deploy-prod.yml`

```yaml
name: Deploy to Production

on:
  push:
    branches: [main]

concurrency:
  group: pages
  cancel-in-progress: false

permissions:
  contents: read
  pages: write
  id-token: write

jobs:
  deploy:
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - uses: actions/checkout@v4
      - uses: actions/configure-pages@v4
      - uses: actions/upload-pages-artifact@v3
        with:
          path: '.'
      - id: deployment
        uses: actions/deploy-pages@v4
```

## Preview site (Cloudflare Pages)

Status: setup pending. Production stays on its current host for now.

1. In the Cloudflare dashboard, go to Workers & Pages, create a Pages project, and connect this GitHub repo.
2. Build command: none. Output directory: `/` (the repo root).
3. Production branch: leave it unset or off for now. Preview deployments are on for all branches.
4. Every branch and every PR then gets its own preview URL. Add the URL to the PR description.
5. The repo is under the Proplr-cloud GitHub org, so an org admin may need to authorize the Cloudflare GitHub app for it before step 1 works.
6. Preview URLs use page-relative paths, so they work from any host. A root-absolute path will break on a preview, which makes previews a good check.

Until the preview is connected, `development` is validated by PR checks and previewed locally (`python3 -m http.server 8080`).

## Daily Flow

```bash
git checkout development && git pull origin development
git checkout -b feature/descriptive-name

git add <files>
git commit -m "feat: short description"

git push -u origin feature/descriptive-name
gh pr create --base development --title "feat: description" \
  --body "What changed and why. Checked at 640, 768, 1024, 1280 px."
```

Use commit prefixes `feat`, `fix`, `content`, `design`, `chore`.

## Release

```bash
git checkout development && git pull origin development
gh pr create --base main --head development --title "release: description" --body "Release notes"
gh pr merge [PR-NUMBER] --merge     # merge commit, not squash
```

## Troubleshooting

```bash
gh run list --limit=3
gh run view [run-id] --log-failed

gh api repos/{owner}/{repo}/pages --jq '.status'

# Force a rebuild
git commit --allow-empty -m "chore: trigger rebuild" && git push origin main
```

If a page loads without styles or the nav is missing, check for a root-absolute path first. That is the usual cause on a sub-path URL.
