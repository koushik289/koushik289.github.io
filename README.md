# Koushik Chowdary Inampudi — Portfolio

**Live URL:** https://koushikinampudi.vercel.app  
**GitHub repo:** https://github.com/koushik289/koushik289.github.io  
**Last deployed:** 2026-05-10  
**Stack:** Single-file vanilla HTML/CSS/JS — no framework, no build step.

---

## Quick start

Open the file locally:
```
open /Applications/Programs/portfolio/index.html
```

Deploy a change to production:
```bash
cd /Applications/Programs/portfolio
git add index.html
git commit -m "update: <what you changed>"
git push
vercel --prod
```
Changes are live in ~15 seconds.

---

## File structure

```
portfolio/
├── index.html               ← the entire site (HTML + CSS + JS)
├── Koushik_Inampudi.pdf     ← resume PDF (linked from Contact panel)
├── README.md                ← this file
├── PLANNING.md              ← design rules and principles
├── TASK.md                  ← status and future ideas
├── .gitignore               ← excludes internal Claude files and prototype
└── prototype/               ← original design reference (not published)
    └── design_handoff_portfolio/
        ├── Portfolio.html
        ├── README.md
        └── src/
            ├── shared.jsx
            └── portfolio.jsx
```

Only `index.html` and `Koushik_Inampudi.pdf` are published to Vercel and GitHub.

---

## How to update content

All content is inline in `index.html`. Sections are clearly commented.

### Update your summary (hero)
Search for `<!-- HERO` → edit the three `<p>` tags inside `.hero-summary`.

### Add / edit a job (Experience panel)
Search for `<!-- EXPERIENCE`. Each job is a `<div class="exp-item" style="--i:N">` block.  
- `--i:0` = first item (animates first), increment for each new job.  
- Update `.exp-period`, `.exp-company`, `.exp-location`, `.exp-role`, and `<ul class="bullets">`.

### Add / edit a project (Projects panel)
Search for `<!-- PROJECTS`. Each project is a `<div class="proj-item" style="--i:N">` block.

### Update skills
Search for `<!-- SKILLS`. Each group is a `<div class="skill-group" style="--i:N">`.  
Edit `.skill-group-label` (group heading) and the `<p>` below it (comma-separated list).

### Update contact details
Search for `<!-- CONTACT`. Edit the `href` and `.c-val` text on each `.contact-row`.  
The LOCATION row is a `<div>` (not a link) — edit the `.c-val` text directly.

### Replace the PDF
Drop the new file into the portfolio folder with the same name:
```
Koushik_Inampudi.pdf
```
Then commit and deploy:
```bash
git add Koushik_Inampudi.pdf && git commit -m "update: resume PDF" && git push && vercel --prod
```

---

## Design tokens (do not change without reason)

| Token | Value | Used for |
|---|---|---|
| `--bg` | `#fafaf7` | Page background (warm ivory) |
| `--bgSoft` | `#f3f1ec` | Projects panel background |
| `--ink` | `#0a0a0a` | Primary text |
| `--inkSoft` | `#6a6a68` | Meta, labels, secondary text |
| `--rule` | `rgba(10,10,10,0.12)` | Hairline borders between rows |
| `--accent` | `oklch(0.5 0.18 255)` | Cobalt — name, active state, metrics |
| `--display` | Space Grotesk | Headings, name, project titles |
| `--mono` | JetBrains Mono | Body text, labels, nav, footer |
| `--ease-out` | `cubic-bezier(0.16, 1, 0.3, 1)` | Panel + item entrance easing |

---

## Animations

| Name | What it does |
|---|---|
| `name-rise` | Hero name lines fade+rise in on load (staggered 0s / 0.1s) |
| `mb-breathe` | Last name line pulses weight 300↔600 infinitely |
| `mb-drift` | Cobalt background blob drifts slowly (22s, fixed position) |
| `mb-pulse` | Green REC dot in nav pulses (1.6s) |
| `panel-fade-in` | Active panel fades in (opacity only, 0.3s) |
| `item-rise` | Each row inside a panel rises in with staggered delay via `--i` |

All animations are disabled when `prefers-reduced-motion: reduce` is set.

---

## Panel navigation — how it works

- Four panels: `experience`, `projects`, `skills`, `contact`.
- All panels are `display:none` by default. Only one is `display:block` (`.active`) at a time.
- Clicking a nav link calls `activatePanel(id)`:
  1. Locks `#panels` min-height to prevent footer snap.
  2. Removes `.active` from the current panel (instantly hides it).
  3. Double `requestAnimationFrame` forces a browser repaint before re-adding `.active` — guarantees the CSS animation restarts fresh every time.
  4. Releases the min-height lock after 600ms (animation settle time).
  5. Smart scroll: only scrolls the wave into view if the user is still at the top of the page.
- Browser back/forward is supported via `history.pushState` + `popstate`.
- URL hash on load (`#projects`, `#skills`, etc.) restores the correct panel.
- Default panel on fresh load: **Experience**.

---

## Deployment

| Platform | URL | How to deploy |
|---|---|---|
| Vercel (primary) | https://koushikinampudi.vercel.app | `vercel --prod` from portfolio folder |
| GitHub Pages (mirror) | https://koushik289.github.io | `git push` — auto-deploys from `main` |

Vercel is the canonical URL used on the resume and LinkedIn.

---

## Change log

### 2026-05-10 — QA pass + publish

**Bugs fixed:**
- `LOCATION` contact row had `href="#"` — clicking it scrolled to page top. Changed from `<a>` to `<div>`.
- Missing `og:url` meta tag — added `https://koushikinampudi.vercel.app`.

**Accessibility improvements:**
- Added `aria-label="Main navigation"` to `<nav>`.
- Added `aria-current="page"` to the active nav link (set/removed dynamically in JS on every panel switch).

**Published to:**
- Vercel: https://koushikinampudi.vercel.app
- GitHub: https://github.com/koushik289/koushik289.github.io

---

### 2026-05-10 — Full redesign (new prototype applied)

**Design system replaced:**
- Old: white/navy (#304891), Inter font, scroll-based section reveal.
- New: warm ivory (#fafaf7), Space Grotesk + JetBrains Mono, cobalt accent (oklch 0.5 0.18 255), tab-panel navigation.

**Navigation:**
- Changed from ABOUT · WORK EXPERIENCE · PROJECTS · CONTACT to EXPERIENCE · PROJECTS · SKILLS · CONTACT.
- Removed "About" section entirely.
- Implemented tab-panel system: hero always visible, sections revealed on nav click (not scroll).
- Added letter-scramble effect on nav hover.
- Added animated underline (scaleX transition) for active state.
- Added browser history API (pushState/popstate) and URL hash restore on load.

**Hero section:**
- Removed role subtitle (BUSINESS ANALYST · ENERGY & UTILITIES · MELBOURNE, VIC).
- Removed old summary paragraph and CTA buttons.
- Added two-line animated name (Space Grotesk, clamp 52–84px).
- Added verbatim 3-paragraph summary from resume.
- Added `mb-breathe` animation on last name line (weight 300↔600).

**Experience panel:**
- All bullet points sourced verbatim from `Koushik_Inampudi.pdf`.
- Three jobs: Energy Locals (Apr 2022–present), Startup Gippsland (Aug–Dec 2021), Swinburne University (Feb–Jul 2021).
- Education & Certifications appended below experience (MIT Data Analytics, SAFe® 6 POPM).
- Staggered `item-rise` animation via CSS `--i` custom property.

**Projects panel:**
- Three projects: Gas Product Launch, Better Bills Guidelines, Energy Bill Relief Fund.
- All descriptions verbatim from resume. No invented metrics or creative language.
- `bgSoft` (#f3f1ec) background to differentiate visually.

**Skills panel:**
- Four grouped skill areas: Problem Solving & Analysis, Strategy & Delivery, Client & Stakeholder, Tools.
- Groups sourced directly from resume skills section.

**Contact panel:**
- Email, LinkedIn, CV download, Location.
- Large display heading "Get in touch." with accent on "touch.".

**Visual effects retained from prototype:**
- SVG feTurbulence grain overlay (fixed, mix-blend-mode multiply).
- Drifting cobalt radial gradient blob (fixed, 22s CSS animation).
- Mouse-trail: 10 fixed dots with opacity fade following cursor.
- Audio-wave divider: 80 bars, heights driven by sin function, lit bar tracks scroll progress.
- Scroll progress percentage in nav top-left.
- Responsive breakpoints at 900px and 720px.
- `prefers-reduced-motion` disables all animations.

**Removed from prototype (not relevant for BA portfolio):**
- "Operating Beliefs" section.
- "Tools are temporary. The thinking isn't." quote.
- "Send the messy brief." contact headline.
- Meta strip (VOL.06 / FILE.001 etc.).

---

### 2026-05-09 — Initial build

- Single-file HTML portfolio created from scratch.
- Content sourced entirely from `Koushik_Inampudi.pdf`.
- First deployment to GitHub Pages and Vercel.
