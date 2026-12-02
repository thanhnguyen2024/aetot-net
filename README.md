# AETOT VIET NAM — aetot.net

Source code of [aetot.net](https://aetot.net), a Vietnamese static website for young creators learning to build social-media channels: short-form video, channel analytics, content strategy and account safety.

Live since 25 November 2026. The site publishes eight original Vietnamese guides, plus About, Contact and Privacy pages.

## Tech

- [Hugo](https://gohugo.io/) static site generator (built with Hugo 0.170.1)
- Theme: [PaperMod](https://github.com/adityatelange/hugo-PaperMod) — a third-party theme, **not included in this repository**; install it under `themes/PaperMod` to build locally
- No database, no server-side code — the build output is plain HTML/CSS

## Build locally

```bash
# install the PaperMod theme first (see its repository for instructions)
hugo --minify
# output goes to public/
```

## Contents

- `hugo.yaml` — site configuration
- `content/` — all pages and posts (Markdown, Vietnamese)
- `static/` — `ads.txt` and the site favicon

## License

MIT — see [LICENSE](LICENSE). The articles are my own original writing.
