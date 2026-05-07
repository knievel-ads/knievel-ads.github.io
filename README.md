# knievel-ads.github.io

Static landing page for the [knievel](https://github.com/knievel-ads/knievel)
ad-serving platform. Published at **https://knievel-ads.github.io**.

```
.
├── index.html   landing page (tagline, why, architecture, quickstart, docs map)
├── api.html     Redoc rendering of openapi.yaml from knievel/main
└── style.css    minimal CSS, no framework
```

The page content lives canonically in
[`knievel-ads/knievel`](https://github.com/knievel-ads/knievel) under
`web/marketing/`. Updates flow from there → here. See that source
README for the rationale and edit conventions.

## Deploy

GitHub Pages serves this repo from `main` / root. No build step.

Settings → Pages → Source: *Deploy from a branch* → `main` /
`(root)`. Pages publishes within a minute of each push.

## Local preview

```sh
python3 -m http.server 4000
# open http://localhost:4000
```

`api.html` requires internet — it loads the OpenAPI spec at runtime
from the canonical location on the platform repo's `main` branch.
