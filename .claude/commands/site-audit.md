---
name: site-audit
description: Full site health check using qa-tester, design-reviewer, content-editor, and deploy-manager agents.
disable-model-invocation: true
---

Run a full health check of Maria's portfolio.

## Audit Scope

### 1. Technical (qa-tester)
Run the full suite across every page:
- HTML validation
- Broken links, internal and external
- Image size report
- Accessibility (WCAG 2.1 AA)
- Lighthouse on every page
- SEO technical: title, description, Open Graph
- Portfolio checks: `experience.html` gated and `noindex`, no plaintext, relative paths only

### 2. Design (design-reviewer)
Review every page for:
- Colour tokens used, no hardcoded hex outside `css/tokens.css`
- Typography consistency (fonts match the tokens in css/tokens.css)
- Spacing from the 4px token scale
- Hover, focus, and active states
- Matches the chosen design direction in CLAUDE.md section 2. Flag generic AI-default styling or stock imagery. If the direction is OPEN, ask Maria
- Sections that look like a generic template default

### 3. Content (content-editor)
Review every page for:
- Voice: em dashes, hustle phrases, overused jargon, false urgency
- Title and description quality, no duplicates
- CTA clarity
- Placeholder copy still left, and anything dated
- Internal links
- Case studies that give away the recipe

### 4. Infrastructure (deploy-manager)
- GitHub Actions runs are healthy
- Last deploy status
- Branch protection on `main` and `development`
- Stale work branches
- Pages settings match what is expected

## Output

```markdown
# Portfolio Audit Report: [Date]

## Summary
[Healthy / Needs attention / Critical issues]
[Pages checked, issues by severity]

## Technical
## Design
## Content
## Infrastructure

## Priority Actions
1. [Critical: fix now]
2. [High: fix this week]
3. [Medium: schedule]
4. [Low: nice to have]

## Not Checked
[Anything that could not be run, and why]
```
