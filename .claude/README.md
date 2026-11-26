# .claude/ map

Everything Claude uses to work on this portfolio. Find the tool by the job.

## I want to close a feature
Run `/close-feature` first. It checks six things: process, orchestration, judgement, research, taste, systems. Then run the agents it flags, then `/ship`.

## Agents (`agents/`): who does what

| Job | Agent |
|---|---|
| Build or fix HTML/CSS/JS | `frontend-dev` |
| Check the build matches the brand | `design-reviewer` |
| Check pages work, links, accessibility | `qa-tester` |
| Shrink and check images | `image-optimizer` |
| Plan pages, nav, structure | `site-planner` |
| Site copy and voice | `content-editor` |
| Branches, PRs, deploys | `deploy-manager` |

### Notes pipeline (blog for notes.html), run in this order
1. `notes-source-intake`: raw material in, one-page brief out (audience and angle)
2. `notes-editor`: brief to draft in Maria's voice
3. `notes-reviewer`: pass/fail gate
4. `notes-image-generator`: image direction, only after PASS

## Commands (`commands/`): shortcuts
`/new-page`, `/update-section`, `/site-audit`, `/review-pr`, `/hotfix`, `/deploy-development`, `/deploy-prod`

## Skills (`skills/`): reference and rules
- `brand-guidelines`: voice and naming rules (set), visual direction (OPEN)
- `figma-to-html`: turning designs into code
- `gh-pages-deploy`: feature to development to main
- `close-feature`: the pre-close gate above

## House rules (apply everywhere)
- No em dashes.
- No overused words: comprehensive, solutions, leverage, seamless, holistic, robust, cutting-edge, synergy, unlock, empower.
- Design direction and stack are OPEN in `CLAUDE.md`. Agents ask Maria, they do not assume.
- Relative paths only, never a leading slash.
- Proplr is named only on the experience page and in case studies. Other clients are never named without approval. Everywhere else use neutral wording.
- If an experience page exists, it stays recruiter-gated and `noindex`.

## Preview
Previews are Cloudflare Pages, one URL per branch and PR. Setup is pending. Steps are in `skills/gh-pages-deploy/SKILL.md`.
