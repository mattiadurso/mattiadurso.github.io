# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Behavioral Guidelines

Source: [multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills/blob/main/CLAUDE.md). Biases toward caution over speed — for trivial tasks, use judgment.

### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

After Implementing:
- Update `.md` files.

### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If 200 lines could be 50, rewrite it.

Ask: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.
- Keep the style consistent, including spaces, color, font etc.
- Never commit untracked unless asked explicitly.

When changes create orphans, remove imports/variables/functions that YOUR changes made unused. Don't remove pre-existing dead code unless asked.

Test: every changed line should trace directly to the user's request.

### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan with verify-steps per step. Strong success criteria let you loop independently; weak criteria ("make it work") require constant clarification.

**Working if:** fewer unnecessary changes in diffs, fewer rewrites from overcomplication, clarifying questions before implementation rather than after mistakes.

---

## Project Overview

Static academic personal website for Mattia D'Urso, deployed via GitHub Pages at `mattiadurso.github.io`. No build system, package manager, or server-side code — everything is plain HTML/CSS/JS pushed directly to GitHub.

## Deployment

Changes go live automatically after pushing to `master`. No build step needed. The `CNAME` file configures the custom domain.

## Site Structure

Four pages — one main personal page (custom CSS) and three project pages (shared Bulma-based template):

**Main personal page** (`index.html` + `stylesheet.css`):
- Custom hand-written layout (originally adapted from the Jon Barron template, since fully rewritten — `stylesheet.css` is ~400 lines of custom CSS, no framework). Fonts: Cormorant Garamond (headings/serif) + Inter (body), loaded inline from Google Fonts
- Single-column flow: `<header class="hero">` (bio + social SVG icons + portrait) followed by a `<section class="section">` containing a `<div class="papers">` list
- Each publication is an `<article class="paper">` card, NOT a table row. Papers in progress are HTML-commented `<article>` blocks that get uncommented on publication (the EPO entry is commented out around line 104, though its project page at `epo/` is already built)
- Images live in `imgs/<project-name>/`

**SANDesc project page** (`sandesc/index.html`):
- Uses Bulma CSS framework with carousel/slider components
- Static assets under `sandesc/static/` (css, js, images, videos, pdfs)
- Meta tags / structured data in the `<head>` are fully filled in for SEO. Unreferenced assets kept locally (unused result figures, the Bulma source map, the unminified Bulma JS) are gitignored

**EPO project page** (`epo/index.html`):
- Same Bulma-based template and `static/` layout as SANDesc (`static/css` and `static/js` were copied from `sandesc/`). Meta tags / structured data are fully filled in for SEO
- Sections: hero + teaser GIF, abstract, contributions, "How It Works" (method), a pose-accuracy/runtime AUC table, "Generalization Across 3D Foundation Models" (VGGT / MapAnything / π³X, each raw vs +EPO), Novel View Synthesis (one figure box with Garden/Bicycle/Flowers/Kitchen rows + a metrics table), BibTeX
- News (newest first): only the two latest `<li>`s show; older ones carry `class="news-old is-hidden"` (Bulma's `.is-hidden`) and are toggled by the `#news-more` "— more — / — less —" link through a small inline `<script>` at the bottom of the page. When adding an entry, put it on top and move the third-newest into the folded set. Release notes come from the "Releases" section of the [EPO README](https://github.com/mattiadurso/EPO) (the repo has no GitHub releases/tags)
- The teaser GIF only animates while on screen: an `IntersectionObserver` (inline `<script>` at the bottom of `epo/index.html`) swaps `.gif-wrap img`'s `src` to a 1×1 transparent pixel when it scrolls out of view and back to `townhall.gif` (served from cache) when it re-enters, which restarts the loop from frame 0. The `.gif-bar` progress bar restarts in sync via the `.gif-bar-paused` class (`animation: none`). `.gif-wrap img` carries an `aspect-ratio: 1600 / 906` so the swap doesn't shift layout
- Results tables carry a `.results-table` class (right-aligned numeric columns, tabular figures) defined at the bottom of `epo/static/css/index.css`
- Paper source is kept in-repo under `epo/` but **gitignored** (see `.gitignore`): `EPO_latex/` (LaTeX, the content source of truth), `figs/` (original figures), `gifs/` (`townhall.mp4`, source for the teaser), and the full PDFs. The page only references committed copies under `epo/static/`: figures in `static/images/` (large renders downscaled to ~760px via `sips -Z`), the teaser `static/images/townhall.gif` (the full ~24 s clip, 1600 px on the long edge, 10 fps, generated from `gifs/townhall.mp4` via ffmpeg palettegen/paletteuse `stats_mode=diff` then `gifsicle -O3 --lossy=600 --colors 24`, ~16 MB — the content is a dense moving point cloud that compresses poorly, so full-res 1080p runs 22–23 MB and fps barely affects size; an H.264 `<video>` was tried but failed to autoplay in Safari and render in Chrome, hence the GIF). The compiled paper is not committed at all — `citation_pdf_url` points at the arXiv PDF
- `epo/plots_png/` (also gitignored) holds standalone PNG renders of the page's chart groups: `group-pose.png` (the AUC@5° + runtime pair with the shared HTML legend), `group-gen.png` (the three generalization charts), and `chart-time-breakdown-horizontal.png` (a Mip-NeRF 360 per-stage time-breakdown chart that is NOT on the page — its source is the local harness `plots_png/time-breakdown.html`, data from the paper's `figs/timings.png`). Regenerate all three with `python3 epo/plots_png/render.py` (drives headless Google Chrome over the DevTools protocol; needs `pip install websocket-client`). The script captures the live `epo/index.html` at a 1400px viewport with chart animations disabled, emulating devicePixelRatio 3 before the charts are created so the Chart.js canvases rasterize at 3× (scaling at capture time instead would stretch 1× canvas pixels and blur)

**TerraSky3D dataset page** (`terrasky3d/index.html`):
- Minimal page on the EPO Revisited look: hero (award badge, Dataset / arXiv / Code links with EPO Revisited's icons as inline SVG, no FontAwesome or jQuery), the 3D viewer, the numbers, BibTeX. `static/css/index.css` is a trimmed copy of `epo_revisited/`'s, with the page's own rules at the end
- Viewer: EPO Revisited's (same slow rotation, points 30% smaller: `DENSE_K` 0.0028, since below ~0.002 surfaces turn see-through; ±60° swing for fronts, stops on the first drag) without edges and split line, plus a Train / Test switch over two tab lists of 12 scenes each. The aerial / ground camera boxes start checked
- Scenes are `static/scenes/<public name>.bin` + `.json` (1M points, 9 MB each, ~216 MB in all), named exactly as on Hugging Face. **Training scenes are shown only by their public ID (`AG_0000`, `G_0063`, …): never put the internal folder names or a mapping to them on the page, in file names or in this repo.** The exporter, which holds that mapping, therefore lives only on the Graz PC (`~/Desktop/terrasky3d_web/export_web.py`, `posebench` env: `python export_web.py <out> [public ids...]`); it fuses the multi-view depth maps. Its `startview.py` computes each start view: the scene is centred and as close as it can be while the building and at least 70% of the cameras stay in the frame through the whole rotation or swing; per-scene tweaks (`az`, `el`, `cams`, `zoom`, `dist`, `look`) sit next to the scene list
- Numbers: the HTML holds v1.1's values, and an inline `<script>` replaces them live from Hugging Face: scenes, images, pairs and version from the statistics table of the dataset card (so keep that table's `| **Name** | train | / | test |` layout), scene types and total size from the `.tar` listing, downloads from `downloadsAllTime`. A failed request keeps the static value. The test split's scene types (9 / 0 / 3) are fixed in the script, since test names carry no type
- `static/images/teaser.jpg` (1200×630, the `AG_0000` cloud) is only the social-share image

## Adding a New Paper to the Main Page

Copy an existing `<article class="paper">` block in `index.html` (e.g., the SANDesc entry around line 175) into `<div class="papers">`, then update:
- `<img class="paper-thumb" src="imgs/<project>/...">` and its `alt`
- `<h3 class="paper-title">` link (arXiv/project URL)
- `<p class="paper-authors">` — each author is an `<a>`; mark the site owner with `class="self"`, use `<sup>` for affiliation indices. Authors are separated by whitespace only (no commas) — the line break between `<a>` tags renders as a single space
- `<p class="paper-affil">` (numbered affiliations, separated by `&nbsp;&nbsp;&nbsp;` spacing, no `&middot;`) and `<span class="paper-venue">` (e.g. `CVPR 2025`)
- `<p class="paper-desc">` — its "here" link is amber (`.paper-desc a`); TerraSky3D's reads "Download dataset here." with "here" linking to the Hugging Face dataset and carrying `class="dataset-link"` instead (`#2563eb`, weight 600, `#93c5fd` underline in `stylesheet.css`) to match the blue dataset badge

Add the thumbnail to `imgs/<project-name>/`. Newest papers go at the top of the list.

### Clickable Badges

Any clickable badge (award, dataset link, etc.) is an `<a class="badge">` with inline `display`/`background`/`color`/`border-radius:6px`/`padding`/`font-size`/`text-decoration:none` styling. Each badge is color-coded by purpose, with a light tinted background and a matching darker text color: 🥈 **Best Paper Award** is red text `#c0392b` on cream `#f5f3e8`, 🤗 **6.6k+ Downloads** (TerraSky3D, links to its Hugging Face dataset) is blue text `#2563eb` on `#eff6ff` — its count is live too: the same inline `<script>` fetches `downloadsAllTime` from `https://huggingface.co/api/datasets/mattia-durso/TerraSky3D?expand[]=downloadsAllTime` (the default `downloads` field is only the last 30 days) and writes it into `#terrasky-downloads`, rounded down to the nearest 100 in thousands (6683 → `6.6k+`); on failure the static `6.6k+` stays, ⭐ **100+ Stars** (EPO, links to its GitHub repo) is the one outlined badge, and its outline is animated: dark text `#24292f` on white with an inline pale-gold `border-color:#fbeec6` (it recolors `.badge`'s transparent 1px border, so the size is unchanged, and overrides the amber hover border; shadow and lift still apply), and a gold comet (`#f1be39`, the ⭐ emoji's gold) running clockwise around it at constant speed, one lap per 4 s. The comet is an `<svg class="star-orbit">` inside the badge (`.badge-stars` makes the badge `position: relative`) holding three identical `<rect width="100%" height="100%" rx="5.5" pathLength="100">`, laid on the border's centre line (`top/left: -0.5px`, `calc(100% + 1px)` size, `overflow: visible`). Each rect carries one dash (head 6% opaque, then 16% at 0.5 and 30% at 0.25 opacity for the tail) written as `stroke-dasharray: 0 <gap> <dash> 0` so all three end at the path start and their heads line up; the same `star-orbit` keyframes animate `stroke-dashoffset` to `-100`. `pathLength="100"` makes dash units a percentage of the perimeter, so the speed is the same on long edges, short edges and corners whatever the badge's width (a rotating `conic-gradient` was tried first but crawls along the long edges and races round the ends). Under `prefers-reduced-motion` the rects stop and drop their dashes, giving a solid `#f1be39` border (the site-wide 0.01ms rule would otherwise make the infinite loop flicker). The badge also starts with a 14px inline GitHub-mark SVG (same path as the hero icon, `vertical-align:-2px` so the badge baseline matches the others). The count is live: an inline `<script>` at the bottom of `index.html` fetches `stargazers_count` from the GitHub API on page load and writes it into `#epo-stars`, rounded down to the nearest 10 (111 → `110+`); if the request fails (offline, rate limit), the static `100+` in the HTML stays. The shared `.badge` hover style (defined in `stylesheet.css`) keeps each badge's own background and only materializes a `#b45309` border, soft shadow, and 1px lift — applied automatically to every badge carrying the class. `.badge` also sets `vertical-align: top` and a `line-height` computed from `.paper-venue`'s own metrics (`calc(0.7rem * 1.65 + 0.5rem - 6px)`, the 6px being the badge's inline 2px padding + 1px border per side), and `.paper-venue` is `vertical-align: top` too — so every badge is exactly as tall as the venue tag and flush with it at every root font size. Keep badges at `padding:2px 8px` or that calc must change.

## Short-link Redirects

`mattiadurso.com/gh`, `/hf`, `/ln`, `/scholar` and `/cv` are root-level `gh.html`, `hf.html`, `ln.html`, `scholar.html` and `cv.html` — each a tiny `noindex` page with a `<meta http-equiv="refresh" content="0; url=…">` (GitHub Pages has no server-side redirects, but serves `/name` from `name.html`). Targets: `https://github.com/mattiadurso`, `https://huggingface.co/mattia-durso`, `https://www.linkedin.com/in/mattiadurso/`, `https://scholar.google.com/citations?user=9FjTo3YAAAAJ&hl=en` (the hero's Scholar link; `&` is written `&amp;` in the HTML), `https://mattiadurso.com/CV/cv.pdf`. They are flat files rather than `<name>/index.html` folders because macOS's case-insensitive filesystem would merge a `cv/` folder into `CV/`. Paths are case-sensitive on GitHub Pages and `/gh/` (trailing slash) doesn't resolve to `gh.html`, so both land on `404.html` (GitHub Pages serves it for any missing path). Its inline `<script>` in the `<head>` lowercases the path, strips slashes, and looks it up in a `links` map of short names plus long aliases (`github`, `huggingface`, `linkedin`, `resume`) and the project pages (`epo`, `sandesc`, `terrasky3d`; `epo_revisited`, `epo-revisited`, `epolm` and `repo` all go to `/epo_revisited/`): `/GH`, `/gh/`, `/github` → `/gh`, `/CV/` → `/cv`, `/TerraSky3D` → `/terrasky3d/`, `/EPO` → `/epo/`. It only redirects when the target differs from the current path, so a missing target can't loop. Otherwise it shows a centered "Page not found" with an animated SVG camera looking around (wobble, sliding pupil, blink, bobbing amber `?`; CSS in the page's own `<style>`, stopped under `prefers-reduced-motion`) and a link home. All asset paths in `404.html` are absolute (`/stylesheet.css`) because it is served at any depth. Paths under `/epala` (a redesign concept for elisabettapala.com that was served there for a while, then taken down; its source stays outside this repo at `~/Desktop/epala.com`) get a "The demo is over" variant instead: the head script adds a `demo-over` class to `<html>`, CSS swaps the `.notfound-only` and `.demo-only` blocks (no flash), the camera dozes with its lens shut and drifting z's, and the title changes. Its files remain in git history (commit `64609f3`). To add a short link, copy a redirect file and change the URL in its three places, then add its name to the `links` map in `404.html`; keep redirects out of `sitemap.xml`.

## Favicon

Root-level `favicon.ico` (16/32/48, rounded corners) and `apple-touch-icon.png` (180, full-bleed square; iOS rounds it): an "MD" monogram in Cormorant Garamond 600, `#fafaf9` on `#1c1917`. Only `index.html` links them in its `<head>` (Google needs the tag on the homepage); every other page, the 404 page and the CV PDF get the icon from browsers' automatic `/favicon.ico` request. Made by rendering the letters in headless Chrome (to get the web font) and centering/resizing/masking in Pillow; no source file is kept.

## Adding a New Project Page

Use `sandesc/` or `epo/` as a template. Create a new subdirectory, copy the `static/` assets, and update the `index.html` content (title, abstract, BibTeX, figures). Fill in all `TODO` meta tags in the `<head>` for SEO, and add the page to `sitemap.xml`. Optimize heavy assets before committing: downscale large figures (`sips -Z 760 file.png`), compress the paper PDF (`gs -sDEVICE=pdfwrite -dPDFSETTINGS=/ebook`), and build any GIF teaser from a source video with ffmpeg (palettegen/paletteuse) + `gifsicle -O3 --lossy`.

## Commits
Always commit with the explicit identity:
```bash
git -c user.name="mattiadurso" -c user.email="mattiadurso98@gmail.com" commit ...
```
No other co-author or collaborator are allowed.