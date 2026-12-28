# jonsowman.com

Static GitHub Pages site for [jonsowman.com](https://jonsowman.com).

## Structure

- `index.html` — homepage
- `projects/` — project index grouped by theme
- `notes/` — index of logs, launch reports and technical notes
- `about/` — background and contact details
- `apex/`, `hab/`, `sgs/`, `electronics/` — existing project sections and articles (URLs unchanged)
- `media/css/site.css` — the single hand-written stylesheet (light/dark, responsive)
- `media/images/` — site images (WebP versions are served via `<picture>` where available)
- `media/data/`, `media/*.pdf`, `media/*.zip`, `media/jonsowman.asc` — downloadable files
- `media/img/` — favicons and app icons

The site is plain static HTML with no build step and no JavaScript. Push to `master` to deploy with GitHub Pages.

## Local preview

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.
