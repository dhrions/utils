# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a documentation and utilities repository written primarily in French. It contains:
- AsciiDoc (`.adoc`) documentation files covering various computing topics
- Python utility scripts and Jupyter notebooks
- Antora configuration for building documentation sites

Building the Antora site: `README.adoc` § Documentation.

## Architecture

### Documentation Structure

- **`docs/`**: Antora documentation site (source of truth), with a `modules/<topic>/pages/` per topic and `docs/modules/ROOT/nav.adoc` for navigation
- **`python/`** at the repo root: reusable code and snippets, separate from the `docs/` narrative content

### Python Utilities

- **`python/`**: Various Python examples and notebooks organized by topic (dataframe, json, folium, click, etc.)
- Dependencies are listed in `python/requirements.txt`, and in a `requirements.txt` of their own for
  `dataframe/` and `nlp/nltk/`; no virtual environment is versioned
- The AsciiDoc link checker that used to live in `scripts/adoc_link_check/` moved to its own
  dedicated repo, `~/repos/adoc-link-checker` — use that repo, never bring a copy back into `utils`

### Conventions

- Documentation is written in AsciiDoc format (`.adoc`)
- Use `:toc:` and `:sectnums:` attributes in AsciiDoc files
- French language is used for documentation content
