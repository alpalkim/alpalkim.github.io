# alpalkim.github.io

Personal website for ALP ALKIM.

## Site Structure

- **Homepage portfolio**: `/index.html` (single static file, no build step)
  - Hero, independent releases, studio work, experience, strengths, a playable mini puzzle and contact
  - Game icons and screenshots live in `/assets/games/`
  - To add a game, copy one of the `<article class="card">` blocks in `index.html`
- **Art and animations**: add files to `/assets/art/` and list them in `/data/art.json` (`type`: `image` or `video`, `src`, `title`, `caption`). The gallery stays hidden while the list is empty.
- **Did you know facts**: the `FACTS` array in `index.html`; one is picked per day.
- **Privacy policies**: `/box-rain-privacy-policy.html`, `/hive-fill-privacy-policy.html`, `/privacy-policy/*.html`, `/scoreblastprivacypolicy.html`, `/privacy-policy.html`

## Local Development

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deployment

This site is compatible with GitHub Pages (static files, no build required).
