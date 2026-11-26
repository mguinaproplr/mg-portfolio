---
name: brand-guidelines
description: Voice, naming, and design guidelines skeleton for Maria Guina's portfolio. Voice and naming rules are set. Visual direction is OPEN until Maria chooses one. Use as the reference for copy and design decisions.
---

# Maria Guina: Brand Guidelines

Status: **skeleton.** Voice and naming are decided. Everything marked OPEN needs Maria's decision. Do not fill an OPEN section with a guess.

Source of truth for shipped visual values: `css/tokens.css`, once it exists. If this file disagrees with it, the CSS wins. Flag the difference.

## 1. Who and what

- **Person:** Maria Guina.
- **Positioning:** Agent experience designer focused on marketing and workflow automation, with a UX/UI design and marketing background. Final wording: OPEN.
- **Audience:** recruiters and hiring managers, and freelance clients, equally.
- **Stance:** a practitioner showing the work, not a prophet predicting the future.

## 2. Voice (decided)

- **Specific and unhurried.** Show the work, do not announce it.
- **Lead with the work and the result,** not credentials.
- **Receipts beat claims.** Real numbers, screenshots, before and after. Anonymize when confidentiality requires it.
- **Quiet, concrete CTAs:** "See the work", "Send a note", "Email Maria".
- **Tone details:** OPEN.

### Hard rules
- No em dashes. Use commas, colons, or periods.
- No hustle phrases: "10x", "game-changer", "level up", "crush".
- No false urgency: no "limited spots", no countdowns.
- No overused words: comprehensive, solutions, leverage, seamless, holistic, robust, cutting-edge, synergy, unlock, empower, revolutionize, best-in-class.
- Do not surface Maria's real-life social circle in copy.
- Never invent numbers, quotes, testimonials, or client names.

### Show the work, not the recipe
Case studies follow Problem, Approach (one high-level line), Result (the number), Visual. A reader should think "she is the person to hire" and should not be able to rebuild it from the page. Leave out exact code, full prompts, keys, wiring, and confidential client names.

## 3. Naming (decided)

- `Maria Guina` is the person.
- Proplr may be named as an employer on the experience page and in case studies.
- Everywhere else (hero, nav, taglines, descriptions, social teasers) use neutral wording: "the founding team", "a company", "client work".
- Other clients and employers are never named without Maria's approval. Pre-listed resume employers are cleared for the Experience page.

## 4. Visual direction (OPEN)

Maria has not chosen a direction. Until she does, do not assume one.

To fill in once chosen:
- Mood in three words: OPEN
- Colour palette and tokens: OPEN (lives in `css/tokens.css`)
- Typography (heading, body, accent): OPEN
- Imagery style: OPEN
- Motion: OPEN
- What to avoid: OPEN

What holds whatever direction she picks:
- Every colour, size, and space is a token. No raw values outside `tokens.css`.
- Text passes WCAG 2.1 AA on its actual background.
- The design has a point of view. It is not a template default (centered hero, three identical cards, gradient button, emoji icons).
- Images show real work, not stock.

## 5. Pages and structure (OPEN)

Wanted: Home, Case studies, About + resume, Services / work with me, Contact, gated Experience. Navigation and order: OPEN. See `.claude/agents/site-planner.md`.

## 6. Quick review checklist

- [ ] Direction is recorded in `.claude/CLAUDE.md` before any visual work starts.
- [ ] Every colour is a token, and text passes AA.
- [ ] Something on the page is unmistakably Maria's, not a template default.
- [ ] Copy has receipts, none invented.
- [ ] No em dashes, no hustle phrases, no overused words.
- [ ] Naming rule respected.
- [ ] CTAs are quiet and concrete.
