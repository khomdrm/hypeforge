# HYPEFORGE ✳

**Make noise. Make waves.** HYPEFORGE is a free, browser-based creator launch studio that turns a short brief into a practical social content kit.

## What it does

- Generates a scroll-stopping hook, caption, call to action, and hashtag set.
- Adapts the creative angle to Instagram, TikTok, LinkedIn, X, or YouTube.
- Tunes voice across five tones and five campaign goals.
- Produces a three-day launch rhythm and platform-specific publishing guidance.
- Scores brief completeness with a transparent heuristic (not a reach or virality prediction).
- Saves up to 50 campaigns locally, with open/delete controls.
- Copies the complete kit, exports Markdown, and creates portable share links.
- Installs as a lightweight PWA and caches core files for offline use after the first visit.
- Ships as a single self-contained HTML page: no build step or runtime dependencies.

## Run locally

No package manager, API key, database, or account is required.

```bash
python -m http.server 4173
```

Open http://localhost:4173.

## Deploy

This is a static site. It can be hosted on GitHub Pages, Netlify, Cloudflare Pages, or any static host. For GitHub Pages, open **Settings → Pages**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save. The site will be served from the generated Pages URL once deployment completes.

## Privacy and limitations

- Campaigns are stored in the visitor's browser using `localStorage`; clearing site data removes them.
- Share links encode campaign content into the URL. Anyone with the link can read that content, so do not include private or confidential information.
- The generator is a deterministic, client-side creative assistant. It does not call a hosted AI model, scrape social platforms, publish posts, or guarantee reach, engagement, or virality.
- No login, tracking pixel, external API, or paid service is required. Google Fonts is an optional external typography resource; system fallbacks remain available.

## Quality

Semantic HTML, keyboard-visible focus, responsive breakpoints, reduced-motion support, input length limits, safe text rendering, and zero runtime dependencies.

## License

MIT — see LICENSE.
