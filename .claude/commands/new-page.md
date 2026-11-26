---
name: new-page
description: Create a new page end to end. Orchestrates site-planner, content-editor, frontend-dev, design-reviewer, qa-tester, and deploy-manager.
disable-model-invocation: true
argument-hint: "[page-name]"
---

Create a new page for Maria's portfolio.

Page to create: $ARGUMENTS

## Workflow

### 1. Plan (site-planner)
- Define the page's purpose, audience, and the action a visitor should take
- Choose the file name (pages live at the repo root) and its place in the nav
- Name the audience it serves (recruiters, clients, or both)
- Outline sections
- Draft the title and description
- List internal links in and out, and any nav or footer change

### 2. Write (content-editor)
- Write the copy following `.claude/CLAUDE.md` section 4
- Write the headline, subhead, and CTA
- Write title, description, and Open Graph text
- No em dashes, no overused jargon, no hustle phrases
- Show the work, not the recipe

### 3. Build (frontend-dev)
- Create the branch off `development`: `git checkout -b feature/$ARGUMENTS`
- Create the HTML file at the repo root
- Load nav and footer with `data-include` from `sections/`
- Use page-relative paths only, never a leading slash
- Use tokens from `css/tokens.css`, BEM class names. If tokens or the design direction are OPEN, stop and ask Maria
- Cover the project's breakpoints
- Add the SEO tags from step 2

### 4. Review (design-reviewer, then qa-tester)
- design-reviewer checks the page against the design system and flags generic defaults
- qa-tester runs the full suite

### 5. Submit (deploy-manager)
- Commit with a clear message
- Push the branch
- Open a PR into `development`

Report the status and the PR link. Ask Maria before pushing.
