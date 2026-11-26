---
name: close-feature
description: Pre-close review gate for Maria's portfolio. Use whenever Maria says close, save and close, finish, wrap up, ship, merge, or open a PR for a feature/* branch. Flags problems across six lenses - process ownership, orchestration, judgement, research, art direction and taste, systems thinking - before the branch is closed.
---

# Close-feature gate

Run this BEFORE committing, pushing, opening a PR, or merging a `feature/*` branch. The goal is to make Maria the owner of the work, not a passenger of AI output. Flag, don't silently fix. Maria decides what to do with each flag.

## Step 0: Gather evidence (read-only)

- `git branch --show-current`, `git status --short`, `git diff --stat` against the base (`development`, or `main` if none)
- Read the actual diff for changed HTML/CSS/JS. Do not judge from filenames.
- Check for surprises: mass deletions, empty working tree, files staged but missing on disk, new files with no references.
- Read `.claude/CLAUDE.md` and the brand playbook reference (`Marias_Brand_Playbook.pdf`, if present) for the standards to measure against.

## The six lenses

For each lens, give one of: ✅ clear, ⚠️ flag, or ❓ question for Maria. Cite the file or line behind every flag. If you have no evidence, say so. Do not mark ✅ by default.

### 1. Process ownership: design the workflow, not just the output
- Did this feature come from a defined workflow (brief → build → QA → review), or was it prompted into existence ad hoc?
- Is the workflow repeatable? Would Maria know how to run it again without this chat?
- Flag work that has no written brief, no acceptance criteria, or no record of why decisions were made.
- Ask: "What's the workflow that produced this, and where is it written down?"

### 2. Orchestration: agents, chats and tools wired together
- Which agents/skills/tools should have touched this (qa-tester, design-reviewer, image-optimizer, content-editor, deploy-manager) and which actually did?
- Flag skipped steps, such as no QA pass before merge, images unchecked, or copy unreviewed.
- Flag work done in one long chat that should have been split, or handoffs that dropped context.
- Offer to run the missing agents. Don't run them without asking.

### 3. Judgement: AI output always looks done
- Assume the output is unfinished until verified. Look for: placeholder copy, lorem, TODOs, dead links, `href="#"`, missing alt text, console errors, untested mobile layout, hardcoded values that should be tokens, fabricated numbers or claims (cross-check receipts in memory).
- Check that stated "done" things were actually run or viewed, not just written.
- Flag anything claimed but not verified. Say what you did NOT check.
- Ask: "What would you check first if you didn't trust this?"

### 4. Research: question Maria, don't summarize for her
- If the feature touched research, interviews, transcripts, audience insights, or positioning, do NOT hand over a tidy synthesis. Maria is training her own research muscle.
- Instead ask 2-3 sharp questions: What pattern did you see before the AI sorted it? What surprised you? What does this evidence contradict in your current direction? Who would disagree, and why?
- Flag decisions that rest on AI-generated summaries with no raw source Maria has read.
- If no research was involved, flag that: "What did you learn from real people for this change?"

### 5. Art direction and taste: a point of view
- Flag defaults. Signs of Claude's built-in look: generic card grids, purple/blue gradients, Inter/system fonts with no intent, rounded-everything, emoji as icons, symmetrical hero + three-feature-row layouts, stock gradients, centered everything, shadows on every element.
- Check against the brand playbook and tokens: palette, type pairing, spacing, editorial/light aesthetic. Flag any value not coming from the tokens.
- Flag any section Maria did not consciously choose. Ask: "Would you have designed this if no AI had suggested it? What's the point of view here that another portfolio couldn't copy?"
- Name specifically what is generic and what a more opinionated version could be. Don't just say "looks generic."

### 6. Systems thinking: one fix must not break other flows
- List what else depends on every changed file: shared CSS/tokens, nav and footer partials, `js/main.js`, page templates, links between pages, meta/OG tags, GitHub Pages paths.
- Grep for usages of changed selectors, classes, IDs, and function names across ALL pages.
- Flag changes to shared files that were only verified on one page. Flag changed IA without updated nav, footer, sitemap, and internal links.
- Check branch flow: feature → development → main, not a skip.
- Ask: "What else did this touch that you haven't looked at?"

## Output format

Keep it short and scannable:

```
Close check: <branch>
1 Process       ✅/⚠️/❓  one line + evidence
2 Orchestration ...
3 Judgement     ...
4 Research      ...
5 Taste         ...
6 Systems       ...

Blockers (need your call): ...
Questions for you: ...
```

## After the report

- Do NOT commit, push, or merge until Maria has seen the report and says go. Flags are advisory: if she says proceed, proceed.
- Never auto-fix a flag as part of this skill. Offer, then wait.
- Keep the tone direct and non-patronizing. She is the founding-team insider; she wants the real problems, not praise.
