# kmiller.dev

My personal website, with project descriptions, research notes, and contact details.

## Preview locally

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Open `http://localhost:8000`. No installation or build step is needed.

## Edit the site

- `index.html`: home page and project links.
- `projects/*/index.html`: short project descriptions.
- `research/anthropic/index.html`: disclosure summary.
- `styles.css`: layout and colors.
- `theme.js`: light and dark mode.

Check local links and both themes after editing. Keep private reports and credentials out of the site.

## Publish

GitHub Pages publishes the root of `main`. Keep `CNAME` (`kmiller.dev`) and `.nojekyll` in place.
