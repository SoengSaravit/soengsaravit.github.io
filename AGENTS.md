# Repository guide

## Website overview

This repository contains Saravit Soeng’s personal research portfolio at [www.soengsaravit.com](https://www.soengsaravit.com).

The site uses static HTML, CSS, and JavaScript. No installation or build step is required. It uses Google Fonts (DM Sans and Manrope) with sans-serif fallbacks and no JavaScript libraries. Research illustrations use SVG and CSS.

This guide describes the current implementation and established design choices. Follow explicit new user requests when they change these choices, and update this guide when the resulting behavior or structure changes. Keep `README.md` focused on the public project overview.

## Website structure

- `index.html`: page metadata, biography, research, experience, education, skills, contact details, and profile links. An inline script in the document head handles refresh behavior.
- `css/portfolio.css`: colors, typography, component styles, layout, and responsive breakpoints.
- `js/portfolio.js`: mobile navigation, active section tracking, research filters, hero name typing, and footer year.
- `images/saravit-portrait.webp`: optimized profile portrait. Original photos remain in `images/`.
- `images/research-iot.svg`, `images/research-address.svg`, and `images/research-voting.svg`: project illustrations. The other research illustrations are defined in `index.html` and styled in `css/portfolio.css`.
- `images/signature.svg`: shared `</s>` signature logo for the header and footer.
- `images/favicon.svg`: full `</s>` signature site icon on a rounded Stone background.
- `CNAME`: custom domain configuration (`www.soengsaravit.com`).
- `docker/`: separate Nginx/Compose configuration with external content and certificate mounts; it is not needed for local preview.

The section IDs are `hero`, `research`, `experience`, `education`, `skills`, and `contact`. Preserve these IDs and their navigation links when restructuring the page. Section headings use `aria-labelledby` references.

Only `css/portfolio.css` and `js/portfolio.js` are loaded as local stylesheet/script entry points. Other files such as `css/style.css`, Bootstrap, jQuery, carousel assets, and `js/main.js` are retained legacy files, not the current implementation. Trace references from `index.html` before editing assets.

## Content and design consistency

- Preserve supplied career dates, institution names, degree/dissertation titles, research descriptions, and profile URLs unless the requested change concerns them. Keep current-role bullets in present tense and previous-role bullets in past tense. Use semantic `<time datetime="YYYY-MM">` elements and en dashes in date ranges.
- The research title is **Global address verification**. Do not revert it to “International address verification.”
- Use the CSS custom properties in `:root` for the palette and shared spacing. The palette is Stone `#ECEBE6` for the page background, Graphite `#2A2D34` for primary text, and Cobalt `#2F5BFF` for buttons and accent blocks. Use warm neutral surfaces, Graphite-derived secondary text, and white text on Cobalt fills. Avoid using Cobalt for small text directly on Stone because that pairing falls below 4.5:1 contrast. Headings use Manrope; body text uses DM Sans.
- Keep the section backgrounds distinct using the `--section-*` tokens: About is plain Stone, Research is light paper with a faint grid, Experience uses a deeper Stone gradient, Education is bright warm paper, and Skills uses warm Stone `#E8E6DF` with a subtle light-to-neutral gradient. Keep the Skills background neutral rather than blue-tinted. These static background effects apply consistently across desktop and mobile without changing content spacing.
- Contact uses a layered gradient from warm paper and Stone to a soft Cobalt glow, with a fine gradient border, rounded corners, a subtle shadow, and Graphite text. Keep the gradients static and text contrast readable throughout. Its LinkedIn action uses the shared Cobalt primary-button style with a decorative external-link arrow; keep the GitHub link readable on the light panel.
- The website logo is the compact, bold `</s>` signature: softly rounded Graphite brackets and a flowing lowercase s with a Cobalt slash. Reuse `images/signature.svg` in the header and footer, keep its proportions, smooth curves, and tight spacing, and give home links the accessible name “Saravit Soeng, home”. The favicon uses the full matching signature on a rounded Stone background, with slightly heavier strokes for small sizes; keep its path shapes synchronized with the main logo.
- The hero name is **Saravit Soeng**, without a Ph.D. suffix. The role line contains the degree, with **AI Convergence Lab** directly below it. Keep one `<h1>`, section headings as `<h2>`, and project/role/degree headings as `<h3>`.
- On a fresh entry at the hero, the name types once with a brief Graphite caret, then stays fully visible. Use a 120 ms interval between characters and a 350 ms pause after the last character. Do not replay it on refresh, browser history restoration, or section navigation. Direct links to other sections skip it. The head script sets `type-name` before paint to avoid a full-name flash and clears it after three seconds as a fallback. The full-width name layer reserves layout space; the accessible name remains complete throughout. Keep both full-name text spans synchronized when editing the name. Show the complete name immediately with JavaScript disabled or reduced motion, and finish any running animation if reduced motion is enabled or the page is left.
- On desktop, hero text is on the left and a modestly sized portrait is on the right. Keep the portrait’s soft asymmetric contour and crop. Its understated frame uses the Stone page tone and a soft Graphite shadow, without a colored offset backdrop.
- On mobile, retain the order: welcome text → portrait → name → role → lab → experience summary → description → research areas → actions/social links. The name is centered below the portrait. The mobile hero uses `display: contents` and explicit grid placement; HTML nesting alone does not determine visual order.
- Research areas remain below the description, separated by middle dots: Computer Vision, Multimodal AI, Big Data, LLM, and VLM. Allow wrapping on smaller screens without leading separator dots.
- Keep the existing hero and contact copy concise. Do not restore the removed `</Saravit>` heading, decorative slogans, or photo captions.
- All research cards share one color treatment: warm Stone preview backgrounds (`--surface-muted`), warm paper card bodies (`--surface`), Graphite text, and Cobalt illustration accents. Set the preview background on `.project-visual`; do not introduce per-project background colors. These are conceptual illustrations, not screenshots of actual products. Keep decorative previews hidden from assistive technology and descriptive content in the card body.
- Experience uses a compact timeline with briefcase markers; Education uses graduation markers and dissertation details. Both highlight the first entry. Recalculate connector positions when changing marker sizes, offsets, or card gaps.
- Technical skills remain simple category/text rows rather than decorative badges or nested cards.

## Responsive layout

The principal CSS breakpoints are 1100, 850, 680, and 360 px. Navigation collapses at **850 px**, while the mobile hero layout starts at **680 px**. Keep the header logo and menu toggle in the same vertical position when the mobile menu opens; the logo's 14 px block margins preserve the first row's height. Research cards use three columns on desktop, two at 850 px and below, and one at 680 px and below. At **360 px** and below, role phrases stack and hero action buttons use one column. Short mobile screens also have a `max-height: 700px` adjustment.

Keep `--header-height`, navigation height, `--section-top-space`, `scroll-padding-top`, and section `scroll-margin-top` coordinated so anchor headings remain below the sticky header. Extra hero padding belongs to the hero, not to other sections. The hero uses viewport-based minimum heights but must grow naturally on short screens; do not clip content to force a one-screen layout.

## Local preview

From the repository root, run:

```sh
python -m http.server 4173 --bind 127.0.0.1
```

Open [http://127.0.0.1:4173](http://127.0.0.1:4173).

Python is needed for this preview command. Node.js is only needed for the syntax checks below, not to serve the website. An available alternative port is fine; stop the preview server you started when finished.

## Editing and behavior

- Keep content and navigation available when JavaScript is disabled.
- Refreshing the page starts at the hero section, whether the URL contains a fragment or the user scrolled manually. Opening a direct section link still follows its anchor. The early head script detects reloads, clears the fragment while preserving the path/query, and temporarily sets scroll restoration to `manual`. On reload, `is-reloading` preserves layout while hiding the unfinished viewport; animation frames wait for the HTML to be parsed, reset scrolling, and reveal the page before deferred scripts or images need to finish. `DOMContentLoaded` and `pageshow` provide fallbacks while that reveal is pending. Restore scroll restoration to `auto` after `pageshow` via `requestAnimationFrame`, and avoid resetting scroll after the page has been revealed so later asset loading does not interrupt the user.
- The head script adds `js-enabled` before the first paint so mobile navigation starts collapsed, and `is-loading` to disable smooth scrolling and scroll anchoring until initial positioning finishes. Do not defer these initial layout states to `js/portfolio.js`: that causes a flash of expanded navigation and old section content. If the external script fails to load, its `onerror` removes `js-enabled` to expose the fallback navigation. With JavaScript disabled, navigation stays visible without these classes. Keep this initialization before styles/deferred application code and preserve the distinction between reloads and ordinary navigation.
- Section navigation uses browser history. Active navigation follows the visible section.
- The mobile navigation breakpoint is defined in both CSS and `js/portfolio.js`; keep them synchronized.
- Research filters update the visible cards, `aria-pressed` state, and the live project count. Cards use `data-category` values that match the buttons’ `data-filter` values. Currently there are six projects: `vision` = 2, `language` = 1, and `systems` = 3. When adding/removing cards, update the initial HTML count and recheck all filter totals.
- CSS and JavaScript URLs in `index.html` include `?v=...` cache versions. When changing a linked stylesheet or script, update its version to the first 10 lowercase characters of that file’s SHA-256 hash.
- The signature logo, favicon, and external research SVGs also use `?v=...` versions; refresh their hashes when editing those assets.
- External links that open a new tab use `rel="noopener noreferrer"` and an accessible new-tab notice.
- Preserve the skip link, visible focus styles, image alternative text, and reduced-motion behavior. The responsive menu is an icon-only 44 px touch target with `aria-label="Toggle navigation"`, `aria-controls`, and synchronized `aria-expanded`. Escape closes it and returns focus; selecting a link, clicking outside, or resizing out of the mobile breakpoint closes it.

To calculate an asset version using Python in PowerShell (replace the path for JavaScript):

```powershell
python -c "import hashlib; from pathlib import Path; print(hashlib.sha256(Path('css/portfolio.css').read_bytes()).hexdigest()[:10])"
```

Change only the corresponding `?v=` value in `index.html`. Documentation-only changes do not require new asset versions.

## Verification

For JavaScript changes, check syntax:

```sh
node --check js/portfolio.js
```

Check inline JavaScript syntax separately when changing the script in `index.html`. This PowerShell command compiles inline scripts without running them:

```powershell
@'
const fs = require('node:fs');
const vm = require('node:vm');
const html = fs.readFileSync('index.html', 'utf8');
for (const [, source] of html.matchAll(/<script\b[^>]*>([\s\S]*?)<\/script>/g)) {
    if (source.trim()) new vm.Script(source);
}
console.log('Inline script syntax passed.');
'@ | node -
```

There is no package manifest, build command, or automated test suite in the repository. Scale verification to the change: documentation-only edits need reference/format checks, while visual or navigation changes need relevant browser checks.

Representative viewport sizes:

| Layout | Width × height (px) |
| --- | --- |
| Narrow phone | 320 × 568 |
| Phone | 390 × 844 |
| Tablet | 768 × 1024 |
| Desktop | 1280 × 720 and 1440 × 900 |
| Landscape phone | 844 × 390 |

For layout changes, include narrow phones and the affected breakpoints. Check text wrapping, page overflow, card/preview alignment, timeline connections, and portrait placement. Preserve text contrast and keyboard focus visibility.

For navigation/JavaScript changes, check menu open/close behavior, Escape/focus handling, all research filters and counts, sticky-header anchor alignment, active navigation at the page bottom, and browser history as applicable. For refresh changes, separately test a section URL reload, a reload after manual scrolling, a fresh direct section link, and preservation of query parameters. Wait for page load and smooth scrolling to finish before assessing positions.

Before delivery, check for console errors, missing local assets, duplicate IDs, broken internal anchors, and unintended changes to public content. Describe any verification limits rather than claiming checks that were not run.

Run `git diff --check` before finishing changes.

## Publishing and hosting

The repository has a custom-domain `CNAME`, but no `.github/workflows` deployment workflow is present. The active hosting/publishing settings cannot be established from these files alone. Confirm them from the configured hosting service when a publishing task requires it; do not assume a local edit or preview is live. The Docker configuration depends on content directories and TLS certificate mounts outside the active page files, so it is not a verified replacement for the current publishing workflow.
