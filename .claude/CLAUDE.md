# CLAUDE.md: Maria Guina Portfolio

Read this before changing anything. Items marked **OPEN** are not decided. Ask Maria, do not guess.

Last merged: 2026-11-26. Combines the 2026-11-26 reset with the new one-page marketing portfolio in `docs/`. The previous direction is saved at commit `66d6dfa`.

## 1. What this is

Maria Guina's work portfolio, marketer and designer in the Greater Toronto Area. It is separate from Proplr. Do not reuse Proplr branding, copy, agents or terms.

- **Audience:** recruiters/hiring managers and freelance clients, equally. Each needs a clear path.
- **Goal:** OPEN
- **Positioning:** OPEN. The page currently says "B2B marketer and storyteller". The earlier draft said "agent experience designer focused on marketing and workflow automation". Ask Maria which leads before changing the hero line.
- **Bio:** OPEN
- **Proof (numbers, projects):** Never invent numbers. Every claim needs a source Maria can point to.
- **Who Maria is:** Independent consultant. Proplr is a client where she is also on the founding team. Never call her a Proplr employee. Junior moving toward intermediate: explain things simply, one step at a time.

## 2. Site

- **Stack:** Plain static website: HTML, CSS, a little vanilla JavaScript. No build step, no frameworks, no npm.
- **Files:**
  - `docs/index.html`: the whole portfolio, one page. This is what GitHub Pages publishes.
  - `docs/assets/`: every image, icon and video the page uses.
  - `source/`: original design file from Claude. Private, gitignored. Reference only.
  - `notes/`: Maria's private to-do notes and the previous portfolio CLAUDE.md. Private, gitignored.
  - `holding/`: temporary holding page.
- **Design:** Keep the look: Fraunces (headings), Inter (body), JetBrains Mono (labels). Google Fonts only. Only Maria's real handwriting (the motto images) should look handwritten. Do not swap fonts or palette without asking.
- **Pages:** One page for now. Separate Case studies, Services and gated experience pages are OPEN and later.
- **Retired:** the old thesis, the four content pillars, the old handle and brand. Do not bring them back.
- **Works on a phone** (about 400px wide) with no sideways scrolling. Alt text on images, keyboard friendly.
- **Private red to-do notes never go on the public page.** Anything shown in red on the page (`.ax-todo`, red `[brackets]`) is a gap for Maria to fill.

## 3. Hosting and deploy

- **Live:** OPEN. Not decided. The old `proplr.io` address is retired, do not use it. Ask Maria where the site should live before publishing anything.
- **Pages source today:** `main`, folder `/`. The site lives in `docs/`, so Pages must be switched to `main` / `/docs` once `docs/` is on `main`. Do this only after the merge, and only with Maria's go-ahead.
- **Sub-path:** served from a sub-path, so use page-relative paths (`assets/x.webp`), never a leading slash.
- **Planned home:** Cloudflare Pages project named `maria-guina` at `https://maria-guina.pages.dev`. Not connected. Needs the repo on Maria's personal GitHub first.
- **Git flow:** `feature/*` to `development` to `main`, by pull request. Never force-push `main`.
- **Contact email:** imbuidomariadiva@gmail.com

## 4. Voice and copy rules

- No em dashes. Use commas, colons or periods.
- No emojis.
- No overused words: comprehensive, solutions, leverage, seamless, holistic, robust, cutting-edge, synergy, unlock, empower, revolutionize, best-in-class.
- Never invent facts, numbers, quotes, testimonials or client names. Unknowns go in [brackets] for Maria.
- Show results, never how Maria's AI systems work inside.
- Proplr naming: Proplr may be named as an employer/client in case study cards and the career journey. The hero line currently names Proplr too ("Currently: marketing and content for Proplr"). That conflicts with the earlier rule to use neutral wording ("a company", "the founding team") outside case studies. **OPEN:** Ask Maria which applies. Check with her before adding internal Proplr details that are not public yet. Other clients are never named without approval.
- Specific over impressive. Show the work and the receipts.
- Tone: OPEN

## 5. How Claude works here

- Run `/close-feature` before closing any `feature/*` branch.
- Agents, commands and skills are mapped in `.claude/README.md`.
- Flag when output is defaulting to generic AI design. Maria wants a point of view.
- Ask before assuming design, stack or content. Do not call something done without checking it.
- Before committing, open `docs/index.html` in a browser and check it looks right.
- Do not commit, push or merge without being asked.

## 6. Known gaps before sharing widely

- Placeholders on the page: `[PHOTO 1-9]`, testimonial names and quotes, `[brackets]` in cards and the career journey.
- Links to private Claude pages (resume, AX portfolio, QA checklist). Replace with public links or files in `docs/`.
- Maria's to-do list is in `notes/todo.md`.

## 7. Do not

- Mention or reintroduce the old handle, old brand, old thesis or four pillars.
- Copy Proplr files into this repo.
- Invent testimonials, metrics or client names.
- Put private notes on the public page.
