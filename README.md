# smart.com.uy

Personal site of Sebastián Martínez Angrisano. Plain static HTML/CSS/JS — no build step, no dependencies. Bilingual (ES/EN) with a toggle; defaults to the browser language and remembers the choice.

```
index.html   # the whole site (markup, styles, script)
assets/      # profile photo, family photos, favicon
```

## Preview locally

```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Editing text

Every piece of copy appears twice: `<span lang="es">…</span><span lang="en">…</span>` (or `<p lang="…">`). CSS hides whichever language isn't active, so always update both.

## Deploying

Upload `index.html` and `assets/` to the web root of the server — that's all it needs.

For GitHub Pages instead: enable Pages (branch `main`, root), add a `CNAME` file containing `smart.com.uy`, and point the apex A records to 185.199.108.153–111.153 and `www` CNAME to `<user>.github.io`.
