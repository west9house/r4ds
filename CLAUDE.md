# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repo Is

The source for the [R for Data Science](http://r4ds.had.co.nz) book by Hadley Wickham and Garrett Grolemund. It is a [bookdown](https://bookdown.org) project — each chapter is an `.Rmd` file in the root directory.

## Building the Book

```r
# Build the full HTML book (output goes to _book/)
Rscript -e 'bookdown::render_book("index.rmd")'

# Build a single chapter for quick iteration
Rscript -e 'bookdown::preview_chapter("transform.Rmd")'

# Install all required R packages declared in DESCRIPTION
Rscript -e 'devtools::install_github("hadley/r4ds")'
```

CI runs `bookdown::render_book("index.rmd")` and deploys the resulting `_book/` directory to Netlify.

## Chapter Order and Build Configuration

- `_bookdown.yml` — controls chapter order via `rmd_files`, sets `new_session: yes` (each chapter knits in a fresh R session), and runs `_common.R` before every chapter.
- `_output.yaml` — defines output formats: `bookdown::gitbook` (HTML) and `bookdown::pdf_book` (xelatex).
- `_common.R` — sets global knitr chunk options applied to every chapter: `cache = TRUE`, `collapse = TRUE`, `comment = "#>"`, figure sizing (`out.width = "70%"`, `fig.asp = 0.618`).

## Chapter Structure Convention

Every chapter `.Rmd` follows this pattern:

1. `# Chapter Title {#cross-ref-label}` — the `{#label}` is used for cross-references elsewhere in the book via `` `\@ref(label)` ``.
2. `## Introduction` — brief framing paragraph.
3. `### Prerequisites` — a `{r setup}` chunk loading required packages (typically `library(tidyverse)`).
4. Topic sections with embedded R code chunks.
5. `## Exercises` sections (renamed from "Practice") with numbered exercises.

Code chunks use the globally set options from `_common.R`; override per-chunk only when necessary (e.g., `eval = FALSE` for install instructions, `echo = FALSE` for generated output like contributor lists).

## Key Files

| File | Purpose |
|------|---------|
| `index.rmd` | Book front matter, welcome page, auto-generated contributor list |
| `_bookdown.yml` | Chapter ordering and build hooks |
| `_output.yaml` | HTML/PDF output configuration |
| `_common.R` | Global knitr options for all chapters |
| `contributors.csv` | Cached contributor data (source of truth) |
| `contributors.R` | Script to refresh `contributors.csv` from GitHub API (requires `gh` package) |
| `figures.R` | Post-build script to collect latex figures from `_bookdown_files/` into `figures/` |
| `r4ds.css` | Custom CSS for the HTML book |
| `ga_script.html` | Google Analytics snippet injected into HTML `<head>` |

## Directories

- `extra/` — draft chapters not included in the main book (not listed in `_bookdown.yml`).
- `rmarkdown/` — standalone example files referenced by the rmarkdown chapter.
- `diagrams/` — source (`.graffle`) and exported (`.png`) diagram files.
- `data/` — small datasets (e.g., `heights.RDS`, `heights.csv`) used in chapters.
- `images/`, `screenshots/` — static images embedded in chapters.
- `_book/` — build output, gitignored.
- `*_cache/`, `*_files/` — knitr cache and figure output, gitignored.

## R Project Settings

From `r4ds.Rproj`: 2-space indentation, UTF-8 encoding, XeLaTeX for PDF. Strip trailing whitespace and append newlines automatically.

## Updating the Contributor List

Run `contributors.R` interactively (requires a GitHub token in the environment for the `gh` package). It reads `contributors.csv`, fetches new contributors from the GitHub API, and overwrites `contributors.csv`. The `index.rmd` welcome page reads this CSV at build time.
