---
name: review-pr
description: Review a pull request with parallel design, content, and QA checks. Compiles a single verdict.
disable-model-invocation: true
argument-hint: "[PR-number]"
---

Review a pull request for Maria's portfolio.

PR to review: $ARGUMENTS

## Review Process

Run three reviews in parallel.

### 1. Design Review (design-reviewer)
- Check changed files against the tokens in `css/tokens.css`
- Confirm colours come from tokens, no hardcoded hex
- Check layout at 640, 768, 1024, and 1280 px
- Check accessibility and focus states
- Look for drift toward generic defaults: card grids, gradients, glow, stock imagery

### 2. Content Review (content-editor)
- Check copy against `.claude/CLAUDE.md` section 5
- Flag em dashes, hustle phrases, overused jargon, false urgency
- Check titles and descriptions
- Confirm CTAs are quiet and concrete ("See the work", "Send a note")
- Confirm case studies show the work, not the recipe

### 3. QA (qa-tester)
- HTML validation
- Link and path check (page-relative only)
- Image size and alt text
- Accessibility
- Performance
- SEO technical
- Portfolio checks: `experience.html` gated and `noindex`, no plaintext or password in the diff

## Output

```markdown
## PR Review: [PR Title]

### Design: APPROVED / CHANGES REQUESTED
[Findings]

### Content: APPROVED / CHANGES REQUESTED
[Findings]

### QA: PASS / FAIL
[Results, and what was not checked]

### Recommendation: APPROVE / REQUEST CHANGES
[Required changes, if any]
```

If all three pass, recommend merging into `development` with squash. Do not merge it yourself.
