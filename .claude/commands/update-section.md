---
name: update-section
description: Update an existing page or section of the portfolio. Orchestrates content-editor, frontend-dev, design-reviewer, qa-tester, and deploy-manager.
disable-model-invocation: true
argument-hint: "[page-or-section] \"description of changes\""
---

Update an existing page or section of Maria's portfolio.

Target and changes: $ARGUMENTS

## Workflow

### 1. Audit Current State (content-editor)
- Read the target page or section
- Report the current copy, structure, and any voice issues
- Say what needs to change

### 2. Apply Changes (content-editor, then frontend-dev)
content-editor:
- Write or revise copy
- Check voice: no em dashes, no overused jargon
- Update title and description if the message changed

frontend-dev:
- Make structural or visual changes
- Follow existing patterns: BEM classes, tokens from `css/tokens.css`
- Keep it working at 640, 768, 1024, and 1280 px

### 3. Validate (design-reviewer, then qa-tester)
design-reviewer:
- Check consistency with the rest of the page and site
- Flag anything that drifts toward generic defaults

qa-tester:
- Run HTML validation on the changed page
- Check image size and alt text if images changed
- Check accessibility on the changed section
- If nav, footer, tokens, or `main.js` changed, check every page, not just one

### 4. Submit (deploy-manager)
- Branch off `development`: `content/update-[name]` or `feature/update-[name]`
- Commit, push, and open a PR into `development`

Report the status and the PR link. Ask Maria before pushing.

## What You Can Update

Pages live at the repo root. Shared pieces live in `sections/`, `css/`, and `js/`.

| Target | File | Notes |
|---|---|---|
| Home | `index.html` | Thesis, 3-step process, selected work |
| Work | `case-studies.html` | Problem, Approach, Result, Visual |
| Notes | `notes.html` | Field notes hub, email signup |
| About | `about.html` | Public brief, "For recruiters" block |
| Contact | `contact.html` | Email, LinkedIn, Instagram |
| Experience | `experience.html` | Gated and `noindex`. Content is encrypted in `assets/experience.enc.json`. Re-encrypt with `scripts/encrypt-experience.mjs`. Never commit the password or plaintext. |
| Nav | `sections/nav/nav.html` | Shared, affects every page |
| Footer | `sections/footer/footer.html` | Shared, affects every page |
| Styles | `css/tokens.css`, `css/styles.css` | Shared. Colours live only in `tokens.css` |

Section classes inside a page follow BEM. Read the page for the real names. Do not guess.
