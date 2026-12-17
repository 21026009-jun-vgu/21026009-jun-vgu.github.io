# Computer Vision — VGU MCS (`21026009-jun-vgu.github.io`)

Personal coursework and group research projects for the **Computer Vision** course in the Master of Computer Science (MCS) program at Vietnamese-German University (VGU).

- **Live Site:** https://21026009-jun-vgu.github.io
- **Setup & Developer Guide:** See [SETUP.md](SETUP.md) for all environment requirements, installation steps performed, authoring instructions, and GitHub Pages deployment settings.

## Quick Start

```bash
# 1. Activate the Python virtual environment
source .venv/bin/activate

# 2. Preview locally with live reload
quarto preview

# 3. Render site (updates _freeze/ for fast GitHub Actions deploys)
quarto render
```

## Directory Structure

- `personal/` — Individual labs, assignments, and notebooks (`.qmd` or `.ipynb`)
- `group/` — Group project milestones, architecture writeups, and evaluation reports
- `_quarto.yml` — Site navigation, theme, KaTeX math, lightbox, and freeze settings
- `.github/workflows/publish.yml` — Automatic build & deployment to GitHub Pages on push to `main`
