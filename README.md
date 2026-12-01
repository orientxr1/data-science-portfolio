# Data Science Portfolio

Source files for my personal data science portfolio, published with **GitHub Pages**.

**Live site:** https://orientxr1.github.io/data-science-portfolio/

## What is in here

| Path | Purpose |
|---|---|
| `index.md` | The website entry page — about me, skills, and the featured project |
| `_config.yml` | GitHub Pages / Jekyll settings (title, description, theme) |
| `images/` | Figures used on the page, exported directly from the project notebook |

## How the site is published

GitHub Pages serves this repository directly from the `main` branch, root folder:

**Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save**

Because `_config.yml` sets `theme: jekyll-theme-cayman`, GitHub's built-in Jekyll build applies a
readable theme to the Markdown. No build step, no dependencies, nothing to install — editing
`index.md` and committing is all it takes to update the site.

## Linked project

The featured project — an early-warning analysis of student failure — lives in its own repository:

**https://github.com/orientxr1/data-science-project**

It contains the notebook, the raw dataset with its licence and citation, a `requirements.txt`, and
the code that regenerates every figure shown here.
