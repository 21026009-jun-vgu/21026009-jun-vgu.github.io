# Quarto GitHub Pages Setup & Developer Record

This document records the environment requirements, exact installation and configuration steps performed to set up `21026009-jun-vgu.github.io` with **Quarto**, and the workflow for developing and publishing Computer Vision coursework (Personal Work & Group Work).

---

## 1. Environment & Tool Requirements

### Host Environment (Verified)
- **OS / Platform:** Linux `x86_64` (WSL2, kernel `6.18.58.1-microsoft-standard-WSL2`)
- **Git:** `/usr/bin/git` (default branch `main`, remote `git@github.com:21026009-jun-vgu/21026009-jun-vgu.github.io.git`)
- **Python:** Python `3.14.4` (`/usr/bin/python3`) with built-in `venv`

### Installed Development Tools
| Tool / Package | Version | Location / Scope | Purpose |
| :--- | :--- | :--- | :--- |
| **Quarto CLI** | `1.11.9` | `~/.local/opt/quarto/1.11.9` (symlinked at `~/.local/bin/quarto`) | Static site generator, `.qmd`/`.ipynb` rendering, live preview |
| **Python `.venv`** | `3.14.4` | `./.venv` (gitignored) | Isolated Python environment for Jupyter execution |
| `jupyter` | `1.1.1` | `./.venv` | Required by Quarto to execute `.qmd` Python blocks & render `.ipynb` |
| `ipykernel` | `7.4.0` | `./.venv` | `python3` Jupyter kernel |
| `jupyterlab` | `4.7.0` | `./.venv` | Local interactive notebook authoring |
| `pyyaml` | `6.0.5` | `./.venv` | YAML parsing for Quarto Jupyter engine |
| `numpy` | `2.5.5` | `./.venv` | Numerical arrays & image matrices |
| `matplotlib` | `3.11.2` | `./.venv` | Plotting images, histograms, feature maps |
| `pillow` | `13.0.0` | `./.venv` | Image loading/saving utilities |

> **Optional Computer Vision libraries** (`opencv-python-headless`, `scikit-image`, `torch`, `torchvision`) are listed as commented entries in `requirements.txt`. You can either install them into `.venv` or run heavy GPU experiments in Colab/another environment and drop the executed `.ipynb` file into `personal/` or `group/`.

---

## 2. Record of Setup Steps Performed

### Step 1 — Inspected Existing Repository & Environment
- Checked workspace `/home/nvdungx/vgu_mcs/21026009-jun-vgu.github.io` (initial state: default GitHub Pages Jekyll starter with `_config.yml`, `README.md`, `LICENSE`, and Jekyll `.gitignore`).
- Verified `python3` (`3.14.4`), `python3 -m venv`, `curl`, `tar`, `git`, and confirmed `~/.local/bin` is already on `$PATH`.

### Step 2 — Installed Quarto CLI (`v1.11.9`, user-local, no `sudo`)
Downloaded the latest stable Linux `amd64` archive from `quarto-dev/quarto-cli` and installed it under `~/.local`:

```bash
curl -fL https://github.com/quarto-dev/quarto-cli/releases/download/v1.11.9/quarto-1.11.9-linux-amd64.tar.gz \
  -o /tmp/quarto-1.11.9-linux-amd64.tar.gz

mkdir -p ~/.local/opt/quarto/1.11.9
tar -xzf /tmp/quarto-1.11.9-linux-amd64.tar.gz -C ~/.local/opt/quarto/1.11.9 --strip-components=1
ln -sfn ~/.local/opt/quarto/1.11.9/bin/quarto ~/.local/bin/quarto
rm -f /tmp/quarto-1.11.9-linux-amd64.tar.gz
```

### Step 3 — Created Local Python Virtual Environment & Dependencies
1. Created `requirements.txt` with core Quarto/Jupyter + scientific plotting packages.
2. Created `.venv` and installed dependencies:

```bash
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
```

### Step 4 — Replaced Legacy Jekyll Starter with Quarto Site Structure
- **Removed:** `_config.yml` (legacy `jekyll-theme-minimal` starter).
- **Updated:** `.gitignore` to ignore `_site/`, `/.quarto/`, `.venv/`, Python caches, and `.ipynb_checkpoints/`, while **keeping `_freeze/` tracked in Git**.
- **Created:**
  - `_quarto.yml` — Website config with `cosmo` (light) / `darkly` (dark) theme toggle, KaTeX math (`html-math-method: katex`), `lightbox: true` (click-to-zoom images), code copy buttons, and `execute: freeze: auto`.
  - `styles.css` — Subtle image borders, card hover transitions, and hero banner styling.
  - `index.qmd` — Home page featuring auto-generated recent grids for **Personal Work** and **Group Work**.
  - `about.qmd` — Course, program, and repository overview page.
  - `personal/index.qmd` & `personal/_metadata.yml` — Searchable/filterable grid listing and shared defaults for individual labs/assignments.
  - `personal/01-sample-edge-detection/index.qmd` — Verified starter Computer Vision post with LaTeX math (Sobel kernels & gradient magnitude) and an executable Python `numpy`/`matplotlib` figure with cross-reference (`@fig-sobel-demo`).
  - `group/index.qmd` & `group/_metadata.yml` — Searchable/filterable grid listing and shared defaults for group projects.
  - `group/01-sample-group-project/index.qmd` — Starter group project report template with multi-author metadata, methodology structure, metrics table, and team contribution table.
  - `README.md` — Repository quick-start documentation.

### Step 5 — Added GitHub Actions Deployment Workflow
- Created `.github/workflows/publish.yml`:
  - Triggers on every push to `main` (and manual `workflow_dispatch`).
  - Installs Quarto `1.11.9` using `quarto-dev/quarto-actions/setup@v2`.
  - Runs `quarto render` (reusing pre-computed outputs from `_freeze/` so CI requires no GPU or heavy CV libraries).
  - Uploads `_site/` via `actions/upload-pages-artifact@v3` and deploys via `actions/deploy-pages@v4`.

### Step 6 — Verified Toolchain & Full Site Render
Executed with `.venv/bin` on `$PATH`:

```bash
source .venv/bin/activate
quarto --version          # -> 1.11.9
quarto check jupyter      # -> Python 3.14.4 (.venv), Jupyter 5.9.1, kernel python3 -> OK
quarto render             # -> Rendered all 6 pages cleanly -> _site/index.html
```

Verified outputs:
- `_site/index.html`, `_site/about.html`, `_site/personal/index.html`, `_site/personal/01-sample-edge-detection/index.html`, `_site/group/index.html`, `_site/group/01-sample-group-project/index.html` all generated with exit code `0`.
- `_freeze/personal/01-sample-edge-detection/index/` populated with cached execution results and rendered Sobel figure.
- Confirmed listing cards on Home, Personal Work, and Group Work display only actual posts (no self-listing of index pages).

---

## 3. Repository Layout

```text
.
├── .github/
│   └── workflows/
│       └── publish.yml                  # Auto-build & deploy to GitHub Pages
├── _freeze/                             # Cached code outputs (COMMIT to Git)
├── _quarto.yml                          # Quarto site configuration
├── _site/                               # Generated HTML output (gitignored)
├── .venv/                               # Local Python venv (gitignored)
├── .gitignore
├── README.md
├── SETUP.md                             # This setup & developer record
├── requirements.txt                     # Python/Jupyter dev dependencies
├── styles.css                           # Custom CSS overrides
├── index.qmd                            # Home page with recent grids
├── about.qmd                            # About & course info
├── personal/
│   ├── _metadata.yml                    # Defaults for Personal Work
│   ├── index.qmd                        # Personal Work listing page
│   └── 01-sample-edge-detection/
│       └── index.qmd                    # Sample personal CV lab (with Python plot)
└── group/
    ├── _metadata.yml                    # Defaults for Group Work
    ├── index.qmd                        # Group Work listing page
    └── 01-sample-group-project/
        └── index.qmd                    # Sample group project report
```

### Why `_freeze/` Is Committed to Git
`_quarto.yml` enables `execute: freeze: auto`. When you run `quarto render` locally, Quarto executes your Python code cells once and saves the outputs/figures under `_freeze/`. When GitHub Actions runs `quarto render` on push, it reuses `_freeze/` instead of re-executing Python — keeping CI builds fast (~15–30 seconds) and allowing you to use local GPUs, private datasets, or PyTorch/OpenCV environments without installing them on GitHub's runners.

---

## 4. Daily Authoring & Development Workflow

### Local Live Preview
```bash
source .venv/bin/activate
quarto preview
```
Opens a live-reloading local server (default `http://localhost:4200` or similar port printed in terminal).

### Adding a New Personal Lab or Group Project

#### Option A — Quarto Markdown (`.qmd`)
1. Create a folder under `personal/` or `group/`, e.g., `personal/02-camera-calibration/index.qmd`.
2. Add YAML frontmatter at the top:
   ```yaml
   ---
   title: "Lab 02: Camera Calibration"
   description: "Zhang's method using checkerboard patterns in OpenCV."
   date: "2026-12-20"
   categories: [calibration, geometry]
   ---
   ```
3. Run `quarto render` locally so `_freeze/` updates with any Python outputs.

#### Option B — Jupyter Notebook (`.ipynb`)
1. Run your notebook locally (in JupyterLab via `jupyter lab`, VS Code, or Google Colab) and save it with outputs intact.
2. Copy the `.ipynb` into `personal/02-my-lab/notebook.ipynb` (or directly into `personal/02-my-lab.ipynb`).
3. Add a **Raw** cell at the very top of the notebook with YAML frontmatter (`title`, `description`, `date`, `categories`) so it displays cleanly in the card grid.
   - Tip: If the notebook was already executed in Colab and you do **not** want Quarto to re-execute it locally, include `execute: enabled: false` in that top Raw cell.
4. Run `quarto render` to verify how it looks.

### Publishing Updates
```bash
source .venv/bin/activate
quarto render
git status
git add .
git commit -m "Add <assignment or project title>"
git push origin main
```

---

## 5. One-Time GitHub Pages Configuration (Required Once)

Because `.github/workflows/publish.yml` uses the official **GitHub Actions** Pages deployment (`actions/deploy-pages@v4`), make sure your GitHub repository is configured as follows before or right after your first push:

1. Push the new Quarto setup to `main`:
   ```bash
   git add .
   git commit -m "Setup Quarto website for Computer Vision coursework"
   git push origin main
   ```
2. Open your repository on GitHub → **Settings** → **Pages**.
3. Under **Build and deployment → Source**, select **GitHub Actions** (instead of *Deploy from a branch*).
4. Go to the **Actions** tab to confirm **Publish Quarto Site to GitHub Pages** succeeds.
5. Visit **https://21026009-jun-vgu.github.io**.

---

## 6. Reproducing This Environment on Another Machine (e.g., Teammates)

```bash
# 1. Clone the repository
git clone git@github.com:21026009-jun-vgu/21026009-jun-vgu.github.io.git
cd 21026009-jun-vgu.github.io

# 2. Install Quarto CLI v1.11.9 (or latest from https://quarto.org/docs/get-started/)
# Linux x86_64 example:
curl -fL https://github.com/quarto-dev/quarto-cli/releases/download/v1.11.9/quarto-1.11.9-linux-amd64.tar.gz -o /tmp/quarto.tar.gz
mkdir -p ~/.local/opt/quarto/1.11.9
tar -xzf /tmp/quarto.tar.gz -C ~/.local/opt/quarto/1.11.9 --strip-components=1
ln -sfn ~/.local/opt/quarto/1.11.9/bin/quarto ~/.local/bin/quarto
rm -f /tmp/quarto.tar.gz

# 3. Create virtual environment and install dependencies
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 4. Preview & build
quarto check jupyter
quarto preview
```
