---
name: figma-to-html
description: Workflow for extracting design specs from Figma and translating them into HTML/CSS for Maria's portfolio. Use when implementing new pages or components from Figma designs.
---

# Figma-to-HTML Workflow

How to turn a Figma design into HTML and CSS for Maria's portfolio. Match the design, but keep it inside the token system.

## Step 0: Check the direction

The visual direction and stack are decided by Maria and recorded in `.claude/CLAUDE.md` section 2. If either is OPEN, or `css/tokens.css` does not exist yet, stop and ask Maria. Do not pick a palette, fonts, or theme for her. If tokens do not exist, the first job is to propose them from the Figma file and get approval.

## Step 1: Extract design tokens

Before writing code, list what the design uses.

### Colour
- Background for each section, text colours, accents, borders.
- Map each one to a token in `css/tokens.css`.
- If a colour has no token, flag it to Maria before adding one.

### Typography
- Family, weight, size, line height, tracking for each text element.
- Map to the font tokens in `css/tokens.css`.
- Flag any font in the design that is not in the tokens. Ask Maria before adding it.
- Note one-off treatments.

### Spacing
- Padding, margin, and gaps for sections, cards, and blocks.
- Map to the spacing scale in `css/tokens.css`. Round off-grid values to the nearest step.

### Layout
- Columns and proportions, max widths (use the layout tokens).
- Behaviour at each breakpoint (use the breakpoints already in the CSS).

### Interactive elements
- Buttons (size, padding, radius, states), links, forms.
- Hover, focus, and transition notes. Use the transition tokens.

## Step 2: Check what already exists

Reuse before building.

```bash
# Existing patterns in the stylesheet
grep -n '^\.[a-z-]* {' css/styles.css | head -80

# Where a pattern is already used
grep -rn 'class="hero' --include="*.html" .
grep -rn 'class="cta' --include="*.html" .
grep -rn 'class="work-' --include="*.html" .
```

Extend with a modifier class instead of copying a block.

## Step 3: Taste check before building

Figma designs can be generic too. Ask:
- Does this have a point of view, or is it a default layout (centered hero, three cards, gradient button)?
- What here could only be Maria's? Name it. If nothing, say so.
- Does it serve both audiences: recruiters (experience, resume) and clients (case studies, services, contact)?
- Does it use stock or AI-default imagery where real work could go?

Flag anything generic to Maria and suggest a stronger option.

## Step 4: Build

1. Start with the narrow viewport (320px).
2. Write semantic HTML first.
3. Add base CSS, then layer up at the project's breakpoints as needed.
4. Use tokens for every colour, size, and space.

### Page template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[Page Title] | Maria Guina</title>
  <meta name="description" content="[150-160 chars]">

  <!-- Open Graph -->
  <meta property="og:title" content="[Title]">
  <meta property="og:description" content="[Description]">
  <meta property="og:image" content="[Image URL]">
  <meta property="og:url" content="[Page URL]">
  <meta property="og:type" content="website">

  <link rel="canonical" href="[Canonical URL]">

  <!-- Fonts: add the font links for the families named in css/tokens.css -->

  <!-- Styles (page-relative paths, never a leading slash) -->
  <link rel="stylesheet" href="css/tokens.css">
  <link rel="stylesheet" href="css/styles.css">
</head>
<body>
  <a href="#main-content" class="skip-link">Skip to main content</a>

  <div data-include="sections/nav/nav.html"></div>

  <main id="main-content">
    <section class="section">
      <div class="container">
        <!-- Section content -->
      </div>
    </section>
  </main>

  <div data-include="sections/footer/footer.html"></div>

  <script src="js/main.js" defer></script>
</body>
</html>
```

### CSS naming (BEM)

```css
/* Block */
.hero { }
.work-split { }

/* Element */
.hero__title { }
.hero__cta { }

/* Modifier */
.hero--compact { }
.section--tight { }
```

## Step 5: Validate

```bash
# HTML check (dev only, nothing is added to the project)
npx html-validate "*.html"

# Serve locally and test at 320, 480, 640, 768, 1024, 1280px
python3 -m http.server 8080  # only if the project stays static

# Accessibility spot check
npx pa11y http://localhost:8080/[page].html
```

Also check:
- Every colour and space is a token.
- If you touched the nav, footer, tokens, or `main.js`, open more than one page.
- Image caps respected (hard cap 3.0 MB, hero 500 KB, card 300 KB).
- No em dashes or overused jargon in any copy you write.

## Common Figma-to-CSS mappings

| Figma property | CSS property |
|---|---|
| Auto layout direction | `flex-direction` |
| Auto layout gap | `gap` |
| Auto layout padding | `padding` |
| Fill (solid) | `background-color` (token) |
| Fill (gradient) | Avoid. Ask Maria. |
| Stroke | `border` (use `--color-border`) |
| Corner radius | `border-radius` (radius tokens) |
| Drop shadow | `box-shadow` (shadow tokens) |
| Blur (layer) | `filter: blur()` |
| Blur (background) | Ask Maria. Often a default-look signal. |
| Opacity | `opacity` |
| Fixed position | `position: fixed` or `sticky` |
| Clip content | `overflow: hidden` |
