# Notifio landing site

Static landing page for **Notifio** — the menu bar app that watches your favourite
creators and news sources and pings you the moment something new happens.

It is a rebadge of the [recordly.dev](https://recordly.dev/) design (layout, CSS and
scroll/hover animations are the original ones), with all Recordly copy, links and
media replaced by Notifio's own. The three product videos were swapped for stills
from the app (hero, Twitch, news feed, YouTube).

## Layout

```
site/
├── index.html      # markup + inlined CSS
├── js/             # module bundle (animations, FAQ accordion, hero motion)
└── assets/         # app screenshots, icon, wordmark
```

## Running it locally

The page uses ES modules, so it needs to be served over HTTP (opening `index.html`
straight from disk will not load `js/`):

```bash
cd site
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploying

`../.github/workflows/pages.yml` publishes this folder to GitHub Pages on every push
to `main`. Enable **Settings → Pages → Source: GitHub Actions** once, then the
workflow will publish the site at `https://he3vn.github.io/Notifio/`.
