# DESIGN.md — McAmner Journal

How the journal looks and feels. Read this before changing CSS, layout, colours,
typography, archive grids, command panels or screenshots.

`AGENTS.md` says how to work in this repo. This file says how the site should look.

- **Source of truth:** `docs/style.css`. When this file and the CSS disagree, the CSS
  wins and this file gets fixed in the same change.
- **Background notes:** `docs/knowledge/design-language.md`, `ui-principles.md`, `anti-style.md`.

---

## 1. Visual Theme & Atmosphere

A system console for thinking. Terminal dashboard, field notebook, sparse and durable.

- Monospace everywhere. The interface is a command surface, not a website.
- Dense, scannable, high contrast. Structure comes from frames and rules, not cards.
- No decoration for its own sake. Atmosphere is earned by content.

It should **not** feel like: a SaaS landing page, a card-heavy portfolio, a generic
blog theme, or a decorative retro/cyberpunk skin with no structure behind it.

---

## 2. Color Palette & Roles

`:root` in `docs/style.css`:

| Token | Value | Role |
| --- | --- | --- |
| `--blue` | `#2f69c7` | Background gradient top |
| `--blue-dark` | `#0d438f` | Background gradient bottom |
| `--orange` | `#e57b4f` | Primary accent: titles, legends, `>>` headings, box borders |
| `--green` | `#59a14f` | Secondary accent: hover, focus rings, Black Iris content |
| `--white` | `#f7f3ed` | Body text |
| `--muted` | `#9f9789` | Metadata, breadcrumb tail, secondary text |
| `--line` | `rgba(229,123,79,0.98)` | Box borders |
| `--soft-line` | `rgba(159,151,137,0.7)` | Quiet dividers |

- Background is `linear-gradient(180deg, var(--blue), var(--blue-dark))` with a faint
  radial highlight in the centre. It is **blue, not black**.
- Boxes darken the blue with `rgba(0,0,0,0.15–0.2)` so text reaches WCAG AA (≥ 4.5:1).
- Orange and green are used at reduced alpha for washes and glows
  (`rgba(229,123,79,0.08)`, `rgba(89,161,79,0.14)`), never as new hues.
- `:root` defines no error colour.

---

## 3. Typography Rules

- Family: `ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace`. No other family.
- Base: `16px`, `letter-spacing: -0.01em`.
- Display (boot title, `h1`): weight 900, `letter-spacing: -0.045em` to `-0.06em`, `line-height: 1`.
- Fluid sizes use `clamp()` with px bounds, e.g. `clamp(17px, 2vw, 27px)` for `.boot-title`.
- Small labels and eyebrows: 10–13px, positive tracking `0.06em–0.12em`.
- Body line-height `1.3–1.4`; long prose up to `1.55`.

---

## 4. Component Stylings

| Component | Markup | Style |
| --- | --- | --- |
| Boot box | `fieldset.boot-box` + `legend.boot-title` | 2px orange border, 3px top, radius 10px, padding `40px 40px 28px`, `rgba(0,0,0,0.2)` fill |
| Breadcrumb | `legend.boot-title span` | `McAmner Journal · section`, tail in `--muted` |
| Command bar | `form.prompt#commandBar` | Text input, slash commands, Enter submits |
| Post box | `article.post-box` | Orange border, radius 10px; `.post-box--bi` uses green for Black Iris |
| Journal box | `section.journal-box` | Command list, `>>`-prefixed orange headings, links styled as commands |
| Focus panel | hover/focus on list items | `SELECTED ITEM` block: id, type, title, detail, command |
| Status bar | `footer.status` | Two columns: shortcut hint + status message |
| Robots | inline SVG of `<rect>` | Pixel figures in orange/green, decoration only |

**Link hover:** colour moves to `--green`, `letter-spacing: 0.04em`, and a 1px chromatic offset
`text-shadow: 1px 0 var(--orange), -1px 0 var(--green)`.
**Focus:** `outline: 2px solid var(--green); outline-offset: 6px`.

---

## 5. Layout Principles

Every page uses the same skeleton, in this order:

```text
fieldset.boot-box        page header: title + context
  legend.boot-title      breadcrumb
  div.about-grid         content left, aside right
form.prompt              command bar
[main]                   article.post-box | section.archive-grid | lists
section.journal-box      navigation commands
footer.status            status bar
```

- Wrapper `.terminal`: `width: min(94vw, 1500px)`, `margin: 28px auto 22px`.
- Prose: `.post-box p` max-width `920px`; post boxes `margin: 28px 0`, `padding: 30px 40px`.
- Boot grid: `1.15fr 1fr`, gap `58px`, with a 3px orange rule between the columns.
- Archive grid: auto-fill columns. Shuffled on load, 15 shown, `/show all` for the rest.
- Static only: one HTML file per page, one CSS, one `site.js`. No framework, npm, build step or CDN.

---

## 6. Depth & Elevation

Flat. Depth comes from borders and darkening, not shadows.

- Boxes are `rgba(0,0,0,0.15–0.2)` over the gradient, plus `inset 0 0 0 1px rgba(0,0,0,0.2)`.
- Glows are thin rings (`0 0 0 3px rgba(89,161,79,0.22)`), not blurred drop shadows.
- CRT scanlines sit on top (`body::after`, 4px period, 3.2% black, `pointer-events: none`).

---

## 7. Do's and Don'ts

### Do

- Use the existing `:root` tokens. Add a role before you add a colour.
- Copy the page skeleton in §5 exactly for new pages.
- Keep indexes dense; one line per item where possible.
- Honour `prefers-reduced-motion` for anything animated.
- Use `loading="lazy"` on every image except the first.
- Check contrast when touching anything drawn over the blue gradient.

### Don't

- Don't add a font family, a new hue, icons, or card grids with shadows.
- Don't scale type with bare `vw`; always `clamp()` with px bounds.
- Don't write noir/cyberpunk copy (see `docs/knowledge/anti-style.md`).
- Don't add a dependency, a build step or a CDN.

---

## 8. Responsive Behavior

- Breakpoints in use: `max-width: 900px`, `min-width: 901px`, `max-width: 480px`.
- At 900px `boot-grid` collapses to one column (gap 28px) and the column rule goes away;
  `about-grid` also stacks on mobile.
- At 480px: boot title 14px, body copy 13–14px, status 12px, journal box padding `18px 14px 20px`.
- Nothing hidden, nothing overlapping. Controls stay reachable on mobile.
- `prefers-reduced-motion: reduce` turns off the signal-map, status and node animations.

---

## 9. Agent Prompt Guide

### Quick reference

Blue gradient `#2f69c7 → #0d438f`, orange `#e57b4f` frames and titles, green `#59a14f`
for hover and focus, text `#f7f3ed`, muted `#9f9789`, monospace only, radius 10px.

### Prompts

- "Add a journal page for X. Follow DESIGN.md §5: boot-box, prompt, post-box, journal-box,
  status. Use only the tokens in §2."
- "Review this diff against DESIGN.md §7 and list every violation with file:line."
