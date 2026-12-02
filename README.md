# Stone Arch Collective

<p align="center">
  <img src="docs/img/logo.svg" alt="Stone Arch Collective" width="220">
</p>

[![MkDocs](https://img.shields.io/badge/Made%20with-MkDocs-526CFE?logo=materialformkdocs)](https://www.mkdocs.org/)
[![Material for MkDocs](https://img.shields.io/badge/Material%20for%20MkDocs-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![GitHub Pages](https://img.shields.io/badge/View%20on-GitHub%20Pages-blue?logo=github)](https://dmccreary.github.io/stone-arch-collective/)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://claude.ai/code)

## Live Site

[https://dmccreary.github.io/stone-arch-collective/](https://dmccreary.github.io/stone-arch-collective/)

## Overview

This repository holds the public website and brand identity for **Stone Arch
Collective**, built with the Material theme for MkDocs (also buildable with
[Zensical](https://github.com/zensical/zensical), the Rust-based successor to
MkDocs from the Material team — see *Deploy to GitHub Pages* below) and
deployed via GitHub Pages. The site currently consists of a home page, a page
telling the story behind the Stone Arch Collective mark — what it depicts,
why an arch, and how the logo itself was rebuilt from a rough raster sketch
into a precise vector through an AI-assisted design process — and a media kit
page with brand assets and usage guidelines.

## What's Here

This is an early-stage brand site, not yet a full content site.

| Item | Detail |
|------|--------|
| Pages | 3 — Home, About the Logo, Media Kit |
| Logo assets | 2 SVGs (current mark + earlier revision), 2 raster PNGs, 1 multi-resolution favicon |
| Custom tooling | `overrides/main.html` — theme override that sets `og:image` / `twitter:image` from a page's frontmatter (works under both MkDocs and Zensical) |

The About page documents how the mark was designed: reconstructed from a
low-resolution sketch into a scalable vector through an iterative,
conversational AI workflow.

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/dmccreary/stone-arch-collective.git
cd stone-arch-collective
```

### Install Dependencies

This project uses MkDocs with the Material theme:

```bash
pip install mkdocs mkdocs-material   # the established builder
pip install zensical                 # the new one
```

### Build and Serve Locally

```bash
mkdocs build
mkdocs serve
# or: zensical build -s
# or: zensical serve
```

Then open `http://127.0.0.1:8000/stone-arch-collective/` in your browser.

### Deploy to GitHub Pages

Deployment is automated via GitHub Actions
(`.github/workflows/docs.yml`): every push to `main` builds the site with
Zensical and publishes it through GitHub Pages' native Actions deployment —
there is no `gh-deploy`/`gh-pages`-branch step to run by hand.

## Repository Structure

```
stone-arch-collective/
├── docs/                       # Site source
│   ├── index.md                # Home page (logo splash)
│   ├── about.md                # About the Logo — brand story
│   ├── media-kit/
│   │   └── index.md            # Media Kit & Brand Guidelines
│   ├── css/
│   │   └── extra.css           # Site styling (logo sizing, etc.)
│   └── img/
│       ├── logo.svg            # Primary logo (header + favicon source art)
│       ├── logo-v1.svg         # Earlier logo revision
│       ├── cover.png           # Raster logo (social preview image)
│       ├── arch-only.png       # Arch mark only, no wordmark (favicon source)
│       └── favicon.ico         # Multi-resolution browser icon
├── overrides/
│   └── main.html               # Theme override: sets og:image/twitter:image from page frontmatter
├── hooks/
│   └── mkdocs_serve_warning.py # MkDocs-only guard: warns when previewed with `mkdocs serve`
├── .github/workflows/
│   └── docs.yml                # Builds with Zensical and deploys to GitHub Pages
├── mkdocs.yml                  # Site configuration (read by both MkDocs and Zensical)
└── README.md                   # This file
```

## Reporting Issues

Found a typo, broken link, or rendering issue?
[Open an issue](https://github.com/dmccreary/stone-arch-collective/issues).

## License

All rights reserved. The Stone Arch Collective name, logo, and site content
are not published under an open-source or Creative Commons license. Contact
the maintainer before reusing any assets from this repository.

## Acknowledgements

- **[MkDocs](https://www.mkdocs.org/)** — static site generator
- **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)** — theme
- **[Zensical](https://zensical.org)** — the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[Claude Code](https://claude.ai/code)** by Anthropic — used to design and rebuild the logo as a scalable vector, and to build this site
- **[GitHub Pages](https://pages.github.com/)** — hosting

## Contact

**Dan McCreary**

- LinkedIn: [linkedin.com/in/danmccreary](https://www.linkedin.com/in/danmccreary/)
- GitHub: [@dmccreary](https://github.com/dmccreary)
