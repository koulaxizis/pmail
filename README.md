# 🏴‍☠️ pmail

**pmail** stands for *Pirate Mail*. Why? Because.

This repository holds the landing page of [pmail.gr](https://pmail.gr), the email server of a true netizen, hosted in the high seas of the internet.

## Structure

```
.
├── index.html             # English page (default)
├── el/index.html          # Greek page
├── 404.html               # "lost at sea" page, served by GitHub Pages for missing paths
├── style.css              # shared styles for all pages
├── fonts/                 # self-hosted Nunito and M PLUS Rounded 1c (woff2 + OFL licences)
├── robots.txt             # allows all, points to the sitemap
├── sitemap.xml            # both language versions, with hreflang
├── og-image.png           # 1200×630 social preview image
├── apple-touch-icon.png   # 180×180 home-screen icon for iOS
├── CNAME                  # custom domain for GitHub Pages (pmail.gr)
├── .github/workflows/
│   ├── site-check.yml     # weekly live-site check (no AI model)
│   └── oros-notify-pr.yml # tells orOS when a pull request is ready for review
├── LICENSE                # MIT
└── README.md
```

### The page

`index.html` and `el/index.html` share the same layout; only the text differs. No JavaScript.

- **`<head>`**: title, description, canonical URL, `hreflang` links between the two languages, Open Graph and Twitter card tags (using `og-image.png`), an inline SVG favicon (a pirate-flag envelope), the Apple touch icon, a preload of the main font and JSON-LD structured data (`WebSite` with its author and the list of other projects).
- **Fonts**: self-hosted in `fonts/`, so no request leaves pmail.gr. Nunito (variable, Latin subset, plus its italic) is the main font. Nunito has no Greek glyphs, so M PLUS Rounded 1c (Greek subset, weights 400/700/800) covers Greek text with a similar rounded look; `unicode-range` in `style.css` makes the browser download only the files a page needs. Both fonts are under the SIL Open Font License 1.1 (`fonts/OFL-*.txt`).
- **`style.css`**: all styling, driven by a few CSS variables in `:root` (`--bg`, `--fg`, `--fg-strong`, `--muted`, `--accent`, `--accent-hover`, `--border`). Centered layout, a short fade-in that is disabled for users who prefer reduced motion. The appearance follows the visitor's system setting, with no switch on the page:
  - **dark** (default) and **light** (`prefers-color-scheme: light`), each with its own `theme-color` in the `<head>` of every page;
  - **high contrast** (`prefers-contrast: more`): pure black/white backgrounds, stronger text colours, links always underlined, a thicker focus ring; forced-colour modes such as Windows High Contrast use the system colours (`forced-colors: active`);
  - **print**: black on white, no animation, no language switch or closing dots, links underlined.

  Every link shows a visible focus ring for keyboard users. When you change a colour, change it in all the blocks above and keep text at WCAG AA contrast (4.5:1) or better.
- **`<body>`**, top to bottom:
  1. `.lang-switch`: link to the other language (EN ⇄ ΕΛ), top right
  2. `h1.title`: the 🏴‍☠️ pmail heading
  3. `.subtitle`: the tagline
  4. intro paragraph
  5. `<section>` with the "why", the list of other projects (`ul.projects`: each link with a one-line `.desc` under it), the link to the news at koulaxizis.gr (`.updates`), the link to this page's own RSS feed (`.updates.feed`), the support link to koulaxizis.gr/support/ (`.coffee`) and the sign-off (`.signoff`)
  6. `.dots`: closing ornament

When you change the text, change it in both `index.html` and `el/index.html`. The project list also appears in the JSON-LD block of both pages and, without descriptions, in `404.html`: keep the three in step.

Links that open in a new tab carry a visually hidden «(opens in a new tab)» / «(ανοίγει σε νέα καρτέλα)» for screen readers (`.visually-hidden` in `style.css`).

## RSS feeds

- `feed.xml` (English, linked from `/`) and `el/feed.xml` (Greek, linked from `/el/`): RSS 2.0, UTF-8, written by hand. Both pages also announce both feeds with `<link rel="alternate" type="application/rss+xml">` in the `<head>`.
- The Greek feed is read by the koulaxizis.gr «Ενημερώσεις» collector (format: `tools/FEEDS.md` in the koulaxizis repo), so it follows those rules: only news a visitor notices (no CI, tests or internal changes), one item per day of changes, titles that read on their own, Greek text approved by Chris first. Every Greek item carries a `<kx:summary>` (namespace `https://koulaxizis.gr/ns/updates`): the entry for koulaxizis.gr, at most 280 characters with exactly one link, written to use that room. The English feed puts the same size of text in `<description>`. Before writing new Greek items, read Chris's corrections in orOS `Claude/Κοινό/shared/feeds/feeds-corrections.md`.
- To add news, put a new `<item>` at the top of **both** feeds with the same date, and update `<lastBuildDate>`. Each item has `<title>`, `<link>`, a `<pubDate>` in RFC 822 (UTC) and a `<guid isPermaLink="false">` of the form `pmail.gr/<lang>/<date>-<slug>`. A guid is never changed or reused, or readers show the item again.

## Running locally

No build step. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server
```

## Deployment

The site is served by GitHub Pages from the `main` branch; `CNAME` points it at `pmail.gr`. Pushing to `main` publishes it.

## Site check

`.github/workflows/site-check.yml` runs every Monday (and on demand from the Actions tab). It checks that `pmail.gr/`, `/el/` and the two feeds `/feed.xml` and `/el/feed.xml` answer 200, that missing paths get the 404 page, that plain HTTP redirects to HTTPS, that the certificates of `pmail.gr` and `www.pmail.gr` are valid for at least 21 more days, that every outbound link on both pages answers, and that the latest GitHub Pages build succeeded. When something fails it opens one issue labelled `site-check` (or comments on the open one); when everything passes again it closes that issue.

## orOS notices

Two events send a short notice in Greek, starting with `[Pmail] `, to orOS as a JSON `POST` (`{"text": "..."}`, with a link):

1. the weekly site check finds a problem (a step in `site-check.yml`, with a link to the run);
2. a pull request is opened ready for review, or a draft is marked ready (`oros-notify-pr.yml`; drafts send nothing).

The address comes only from the repository secret `OROS_WEBHOOK_URL` (Settings → Secrets and variables → Actions). Without it both steps skip quietly. A failed notice only leaves a warning in the run: it never changes the site check's result. `oros-notify-pr.yml` uses `pull_request` (GitHub blocks `pull_request_target` in public repositories since 2 December 2026) and runs only for branches of this repository, so pull requests from forks are skipped; it checks out no code, and the PR title reaches the shell only through `env` and the JSON only through `jq`.

## License

[MIT](LICENSE) © Christos Koulaxizis
