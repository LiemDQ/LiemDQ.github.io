# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Personal blog at https://liem.ca, built with Hugo and a customized fork of the Anubis theme. There are no tests or linters; a clean `hugo` build is the check.

## Commands

```sh
git submodule update --init themes/anubis   # required after a fresh clone
hugo server -D                              # local preview, including drafts
hugo --gc --minify                          # production build into public/ (gitignored)
hugo new posts/my_post.md                   # new post from archetypes/default.md (starts as a draft)
```

CI pins Hugo **extended 0.145.0** (`HUGO_VERSION` in `.github/workflows/gh-pages.yml`). Use the same version locally, since theme templates have broken across Hugo releases before.

## Deployment

Every push to `main` builds and deploys to GitHub Pages. Drafts are excluded, so `draft: true` is what keeps an unfinished post on `main` from going live.

## Theme

`themes/anubis` is a git submodule pointing to the author's own fork (`LiemDQ/hugo-theme-anubis`), which has diverged from upstream (ET Book fonts, sidenotes, link styling). There are two ways to change the site's look or templates:

- **Override in this repo**: a file under `layouts/` shadows the theme file at the same path. Current overrides: `layouts/_default/_markup/render-image.html`, `layouts/partials/header.html` (icons on the right) and `layouts/_default/rss.xml` (posts only, plain-text summaries). CSS overrides go in `assets/css/custom.css`, which `customCSS` in `hugo.toml` appends to the theme stylesheet.
- **Edit the fork**: commit and push inside `themes/anubis` first, then commit the updated submodule pointer here. CI checks out submodules, so an unpushed theme commit breaks the deploy.

`.gitmodules` also lists `gokarna` and `congo`, but neither is actually checked in as a submodule; ignore them.

## Writing posts

Posts are single files in `content/posts/`, with snake_case filenames that become the URL. Images go in `static/img/<post>/` and are referenced as `/img/<post>/file.png`. Front matter uses `title`, `draft`, `date`, `author` and `categories`; the archetype omits the last two, so add them by hand.

Several behaviors come from the interaction of site config, theme and markup:

- **Math**: MathJax runs on every page (`math = true`) with `$...$` inline and `$$...$$` for display. A literal dollar sign must therefore be written `\\$` (e.g. `\\$35,000/ton`), or the text between two dollar signs renders as math.
- **Footnotes are sidenotes**: standard `[^1]` footnotes are floated into the margin on wide screens by the theme's `assets/js/main.js`, and stay as endnotes on narrow ones.
- **Images**: the render hook turns the Markdown image *title* into a caption: `![alt](/img/x.png "Caption")` produces a `<figure>`; without a title it is a plain `<img>`.
- **Raw HTML** is enabled (`unsafe = true`). Posts use a hand-written `<figure>`/`<figcaption>` when a caption needs links or the image needs a width. Markdown is not processed inside these blocks, so use `<a href>` for links.
