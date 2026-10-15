# Marketing Site

The project website at [karthik-beta.github.io/AI-Job-Resume-Matcher](https://karthik-beta.github.io/AI-Job-Resume-Matcher/) is a single static page in [`site/`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/tree/master/site): hand-written HTML, CSS and JavaScript with no framework and no build step. It explains the product, shows an animated example run, offers the one-line installers with a copy button, and links to the repository. It self-hosts its font and images, so it makes no third-party requests. A GitHub Actions workflow publishes the folder to GitHub Pages whenever it changes on `master`. It is separate from the in-app landing page at `/` (see [Frontend](Frontend#routes)), though both share the brand, tokens and copy style.

## Files

| Path | Size | Purpose |
| --- | --- | --- |
| [`site/index.html`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/site/index.html) | ~25 KB | The page |
| [`site/styles.css`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/site/styles.css) | ~18 KB | All styles, including the 404 page's |
| [`site/main.js`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/site/main.js) | ~6 KB | Example-run animation, OS switch, copy button |
| [`site/404.html`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/site/404.html) | ~1.4 KB | "Page not found", served by GitHub Pages for any missing path |
| `site/assets/logo.svg` | 302 B | Favicon (SVG) and 404 header mark; copy of `docs/brand/mark.svg` |
| `site/assets/favicon.ico` | 2 KB | Favicon fallback; copy of `apps/web/app/favicon.ico` |
| `site/assets/apple-touch-icon.png` | 4 KB | 180 px touch icon; copy of `apps/web/app/apple-icon.png` |
| `site/assets/social-preview.png` | 118 KB | Open Graph and Twitter image (1280 × 640); copy of `docs/social-preview.png` |
| `site/assets/analyze.png`, `matches.png` | 66 KB, 40 KB | Screenshots; copies of `docs/screenshots/analyze.png` and `matches.png` |
| `site/assets/fonts/schibsted-grotesk-latin.woff2` | 47 KB | Schibsted Grotesk v1.100, Latin subset, variable weight |
| `site/assets/fonts/LICENSE.txt` | 302 B | Font attribution and SIL Open Font License 1.1 notice |

Every image in `site/assets/` is a byte-for-byte copy of a file under `docs/` or `apps/web/app/`. When a screenshot or icon changes, copy it into `site/assets/` too ([CONTRIBUTING.md](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/CONTRIBUTING.md#website)). Only two of the four screenshots are used: `home.png` and `settings.png` are not on the site.

## `index.html`

### Head

| Element | Value |
| --- | --- |
| Title | "Job Matcher: match job listings to your resume" |
| Description, Open Graph, Twitter | Product summary; `og:image` is the absolute URL of `assets/social-preview.png` with width, height and alt text; `twitter:card` is `summary_large_image` |
| Canonical | `https://karthik-beta.github.io/AI-Job-Resume-Matcher/` |
| `theme-color` | `#eef1ec` (Paper) |
| Icons | `assets/favicon.ico` (32 × 32), `assets/logo.svg` (SVG), `assets/apple-touch-icon.png` |
| Structured data | JSON-LD `SoftwareApplication`: free (`price: 0`), MIT licence, Windows/macOS/Linux, `BusinessApplication`, author Karthik P, screenshot `assets/analyze.png` |
| Inline script | Adds `js` to `<html>` before first paint, and `js-play` unless the user prefers reduced motion |
| Font | `<link rel="preload" as="font" type="font/woff2" crossorigin>` for the woff2 |
| Assets | `styles.css`, then `main.js` with `defer` |

### Sections

| Order | Element | Content |
| --- | --- | --- |
| 1 | `a.skip` | "Skip to content" link to `#main`, visible on focus |
| 2 | `header.masthead` | Inline SVG mark and "Job Matcher"; nav with "Self-hosting guide" (hidden under 30rem) and an outline GitHub button with an inline GitHub icon |
| 3 | `section.hero` | `h1` "Every new job listing, read against your resume.", lead paragraph, the installer (OS switch, both commands, copy buttons), fine print on licence, Docker and demo mode |
| 4 | `section.run` | The example-run "sheet": counters (Found, Eligible, Checked, Matches), a "Run again" button, the "wall" of 32 listing titles, a verdict panel and a key explaining the four title states |
| 5 | `section.steps#how-it-works` | "How a run works": four steps, each with a large count (32 found, 7 eligible, 5 checked, 2 matches) that ties back to the example run |
| 6 | `section.shots` | "The app": the Analyze and Matches screenshots, cropped to the app's content column, with captions |
| 7 | `section.needs` | "What it takes to run": Docker and resources, the two optional API keys, where data goes |
| 8 | `section.band#install` | Ink band "Run it on your computer": what the installer does, links to the script and the self-hosting guide, a second installer, and three first-run steps |
| 9 | `section.built` | "How it's built": stack summary and five engineering points linking to source files |
| 10 | `footer.footer` | Licence line and links to the source, self-hosting guide, configuration and releases |
| 11 | `p.vh[role=status]` | Visually hidden live region that announces "Install command copied" |

### The example run

The wall lists 32 job titles as inline display type, separated by slashes. Each title is a `.t` element with `data-v` set to one of four states:

| `data-v` | Meaning | Count | Final look |
| --- | --- | --- | --- |
| `f` | Dropped by the filters | 25 | Struck through, in `--ink-faint` |
| `w` | Eligible, waits for the next run | 2 | Unchanged |
| `n` | Checked, no match | 3 | `--ink-soft`; a `<button>` |
| `m` | Checked, match | 2 | Yellow highlighter stroke plus a check glyph; a `<button>` |

Each title carries a visually hidden suffix that states its outcome (for example ", dropped: Senior is in the title"), so a screen reader gets the result without the animation. The checked titles are buttons with `aria-pressed`, `data-company` and `data-reason`; choosing one fills the verdict panel, which is an `aria-live="polite"` region.

## `main.js`

The script is a single IIFE with two features.

### Example-run animation

- **Selection.** Clicking a checked title sets `aria-pressed` on it (and clears it on the others), switches the badge between "Match" (`badge-match`) and "No match" (`badge-no-match`), and copies the title, company and reason into the verdict panel.
- **Reduced motion.** If `<html>` lacks `js-play`, the script stops after wiring selection. The markup already shows the finished run, which is what reduced-motion and no-script visitors see.
- **Playback.** `reset()` clears all states and sets the counters to 32 / 32 / 0 / 0. `play()` then:
  1. Strikes the 25 dropped titles one by one, 34 ms apart starting at 250 ms, counting Eligible down.
  2. After a 450 ms pause, checks the five checked titles 380 ms apart: each turns Match green (`is-checking`) for 240 ms, then settles (`is-done`), incrementing Checked and, for matches, Matches.
- **Trigger.** An `IntersectionObserver` starts `play()` once the wall is 30% visible, then disconnects. "Run again" calls `play()` at any time; it is hidden without `js-play`.

The strike and the highlighter are `linear-gradient` backgrounds whose `background-size` animates from 0% to 100% width over 0.32 s, with `box-decoration-break: clone` so a wrapped title gets one stroke per line. The check after a matched title is a CSS mask and fades in, so a match does not rely on the pale yellow alone.

### Installer switch and copy

- **OS switch.** Each `[data-installer]` has two `aria-pressed` buttons. Choosing one shows the matching `[data-command]` and hides the other, in both installers on the page at once. The initial choice is Windows if the user agent contains "Windows", otherwise macOS/Linux/WSL.
- **Copy.** The button copies the command's text with `navigator.clipboard.writeText`, changes its label to "Copied" for 2 seconds, and writes "Install command copied" to the status region. Without clipboard access, or if the write fails, it selects the command text so the visitor can copy it by hand.
- **No JavaScript.** Without the `js` class, CSS hides the OS switch and the copy buttons and shows both commands with their OS labels.

## `styles.css`

Plain CSS with custom properties copied from the app's theme (listed in [Design Tokens](Design-Tokens#marketing-site-tokens-sitestylescss)). Notable parts:

| Area | Detail |
| --- | --- |
| Font | `@font-face` for Schibsted Grotesk, weights 400 to 900, `font-display: swap`. A comment records that a metric-matched Arial fallback was tried and measured worse (layout shift rose from 0.0001 to 0.03). |
| Type scale | `--step-0` to `--step-4` (0.875rem to 3.75rem); the hero `h1` is fluid with `clamp(2.625rem, 1.5rem + 5vw, 4.5rem)`, weight 800, −0.035em tracking. |
| Layout | `.wrap` caps content at `--max` (72rem) plus gutters; sections space with `--section` (`clamp(4rem, 3rem + 5vw, 7.5rem)`); grids switch on at 40rem, 52rem and 60rem. |
| Rules | Lists start with a 1 px Ink rule and separate items with `--rule` hairlines, matching the app. |
| Focus | `:focus-visible` draws a 3 px Match outline with a 3 px offset; on the Ink band the outline is Marker yellow. |
| Screenshots | `.shot` crops each image to the app's content column using `--crop-x`, `--crop-w` and `--crop-h`, so the image files stay identical to `docs/screenshots`. |
| Performance | Sections below the first screen use `content-visibility: auto` with `contain-intrinsic-size: auto 900px`. |
| Reduced motion | Title transitions are removed under `prefers-reduced-motion: reduce`. |
| Colour scheme | `color-scheme: light`; there is no dark theme. |
| 404 | `.not-found-links` styles the 404 page's links. |

## `404.html`

GitHub Pages serves `404.html` for a missing path at any depth, for example `/AI-Job-Resume-Matcher/a/b/c`. Relative links would then resolve against the wrong directory, so every link, stylesheet and icon in the file is absolute under the project path: `/AI-Job-Resume-Matcher/styles.css`, `/AI-Job-Resume-Matcher/assets/logo.svg`, `/AI-Job-Resume-Matcher/`. The page sets `robots` to `noindex`, reuses the masthead and hero styles, and offers "Go to the Job Matcher page" and "Source on GitHub". If the repository is renamed, these paths must change.

## Preview locally

Serve the folder with any static server, for example:

```bash
python -m http.server 5180 --directory site
```

Then open http://localhost:5180/. The 404 page's absolute links point to `/AI-Job-Resume-Matcher/…`, so they only resolve on GitHub Pages (or under a server that mounts `site/` at that path).

Biome lints and formats `site/styles.css` and `site/main.js` with the rest of the repository (`bun run lint`).

## Deployment

[`.github/workflows/pages.yml`](https://github.com/Karthik-beta/AI-Job-Resume-Matcher/blob/master/.github/workflows/pages.yml) publishes the site. It only deploys; the checks run in `ci.yml` (see [CI/CD and Releases](CI-CD-and-Releases)).

| Setting | Value |
| --- | --- |
| Triggers | `push` to `master` that changes `site/**` or the workflow file; `workflow_dispatch` (manual) |
| Permissions | `contents: read`, `pages: write`, `id-token: write` (the OIDC token proves where the artifact came from) |
| Concurrency | Group `pages`, `cancel-in-progress: false`, so a running deploy finishes and a later push queues behind it |
| Environment | `github-pages`, with the URL from the deploy step's `page_url` output |
| Runner | `ubuntu-latest` |

```mermaid
flowchart LR
  push["push to master<br/>touching site/**"] --> checkout["actions/checkout@v7"]
  manual["workflow_dispatch"] --> checkout
  checkout --> configure["actions/configure-pages@v6"]
  configure --> upload["actions/upload-pages-artifact@v5<br/>path: site"]
  upload --> deploy["actions/deploy-pages@v5"]
  deploy --> live["karthik-beta.github.io/AI-Job-Resume-Matcher"]
```

Because there is no build step, the `site` folder is uploaded as the artifact unchanged. The repository's Pages source must be set to GitHub Actions for `deploy-pages` to publish.
