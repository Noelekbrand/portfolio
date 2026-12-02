# Portfolio: Noel Ekbrand

Personal portfolio for job hunting. Plain HTML and CSS, no build step, hosted on GitHub Pages at https://noelekbrand.github.io/portfolio/ (published from `main`).

The whole site is in English. Only the English CV is linked.

## Structure

```
index.html                  Start page: hero, Selected work, Also built, Get in touch
about.html                  About, skills table, CV
projects/<case>.html        One page per case (thesis, automotive-hil-sim, pwm-controller, servo)
projects/HIL-Dimmer.html    Redirects (old URLs, keep them so old links work)
projects/robotmaze.html, projects/electricmotor.html
404.html                    Uses absolute /portfolio/ paths
assets/css/style.css        All styles, brand tokens in :root
assets/img/<case>/          Images per case
assets/video/               Short muted loops only (mp4)
docs/test_report.html       pytest-html report linked from the HIL case
CV_Noel_Ekbrand_2026.pdf    The CV. Replace the file, keep the name, so links keep working.
favicon.svg, sitemap.xml, robots.txt
```

Every page repeats the same `<head>`, header, footer and the small nav script. The `<head>` ends with the GoatCounter script (cookie free visitor stats, dashboard at https://noelekbrand.goatcounter.com). Add it to every new page, but not to the redirect pages. When you change one of them, change it on every page. Paths are relative (`../` from `projects/`). Add new pages to `sitemap.xml`.

## Brand ("Verkstad")

- Colors (dark theme): bg `#1C1D1F`, surface `#2E3034`, muted `#8A8F96`, text-2 `#A3A8AF`, text `#E6E7E9`, accent `#F26B1D`, accent hover `#FF8A4C`. Text on orange buttons is `#1C1D1F`. Use the CSS variables, never new colors.
- Fonts: Space Grotesk 500/700 for headings, Inter 400/500/600 for body (Google Fonts).
- Sizes: H1 52 px / 1.08, H2 32 px, H3 20 px, body 16 to 18 px / 1.6, labels 12 to 13 px uppercase with 0.1em spacing.
- Shapes: 6 px radius on buttons and cards, thin `#2E3034` dividers. No gradients, shadows or emojis.
- Monogram: "NE" in a square, top right corner in orange (`assets/img/brand/monogram.svg`).
- Positioning: "I take ideas from simulation to working hardware." with "working hardware." in orange (`<span class="hl">`).

## Tone

Concrete and direct. Say what was built and what it gave. Verbs first, short sentences, no superlatives. Numbers only when true. Avoid "passionate", "innovative", "results driven". Write example texts without hyphens (write "collision free", "end to end", "non blocking").

## Case template

Each case page has, in this order:

1. Back link, label (context and year), H1, lead sentence (same as the card text on the start page), meta row (Role, Setting, Code link if public)
2. Cover image (`.case-cover`)
3. Sections: **Problem**, **My role**, **Solution** (short intro or bullet list), **Result** (optional `.stats` row with three true numbers), **Tools** (`.tools` list)
4. Figures between sections with a short caption
5. `.next-case` links to the previous and next case

Copy an existing case page (for example `projects/servo.html`) as the starting point. Then add a card in `index.html` under Selected work, link it from the neighbouring case pages, and add it to `sitemap.xml`.

## Images and video

- JPG for photos and renders (quality about 82), PNG for diagrams and screenshots.
- Max width about 2000 px for covers, 1600 px otherwise. Aim for under 300 kB per image.
- Always set `width`, `height` and `alt`. Use `loading="lazy"` on everything below the fold.
- Video: short mp4 loops under 3 MB with a poster image, `autoplay muted loop playsinline`. No .mov files and no long demo films in the repo.
- Source material lives outside the repo (the project folder `fas2/`). Only optimised files go in `assets/`.

## Truth rules (never break these)

- The thesis ran in simulation only (RobotStudio). Do not claim it ran on the real robot or that it follows a safety standard. ISO 10218 was not used.
- The HIL repo's CI (GitHub Actions) lints, validates the DBC and checks files. It does not run the HIL tests. Those run locally with MATLAB.
- The servo course code is not published and should not be linked.
- PWM project: 61 checks in 8 test functions, all pass. There is no error state.
- Case 4 (PLC, TIA Portal) is shown as "In progress" until it is built. The ESP32 robot car stays in Also built as in progress until it is finished with CAD renders.

## Workflow

Work on a branch, open a PR with desktop and mobile screenshots, Noel merges. Check at 390 px width (no horizontal scroll) and 1440 px before opening the PR. Preview locally with `python3 -m http.server` from the repo root.
