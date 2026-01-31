# Blog dabrowski.io - Agent Instructions

## Project Overview

This is a minimalist developer blog built with Zola (Rust-based static site generator), hosted on GitHub Pages at dabrowski.io.

For detailed technical specifications, see: @./SPECIFICATIONS.md

## Tech Stack

| Component | Technology |
|-----------|------------|
| Static Site Generator | Zola (v0.19+) |
| CSS Framework | Pico CSS (classless) |
| Hosting | GitHub Pages |
| Comments | Giscus (GitHub Discussions) |
| Analytics | GoatCounter |
| Domain | dabrowski.io |

## Project Structure

```
.
├── config.toml           # Zola configuration
├── content/
│   ├── _index.md        # Homepage
│   ├── blog/            # Blog posts
│   │   ├── _index.md
│   │   └── *.md
│   └── pages/           # Static pages (about, contact)
├── sass/                # Custom SCSS overrides
├── static/              # Static assets (images, fonts)
├── templates/           # Tera templates
│   ├── base.html
│   ├── index.html
│   ├── page.html
│   ├── section.html
│   └── partials/
└── themes/              # (optional) Zola themes
```

## Development Commands

```bash
# Install Zola (macOS)
brew install zola

# Development server with live reload
zola serve

# Build for production
zola build

# Check for errors
zola check
```

## Content Guidelines

- All content in English
- Blog posts in `content/blog/` as Markdown files
- Use TOML frontmatter for metadata
- Code blocks with language specifier for syntax highlighting

## Frontmatter Template

```toml
+++
title = "Post Title"
date = 2026-01-31
description = "Brief description for SEO"

[taxonomies]
tags = ["rust", "programming"]
+++
```

## Styling Rules

- Keep CSS minimal - rely on Pico CSS defaults
- Custom styles only in `sass/custom.scss`
- Dark mode via `prefers-color-scheme` + manual toggle
- No JavaScript except: search, Giscus comments, GoatCounter

## Deployment

Automatic via GitHub Actions on push to main branch.
Output goes directly to GitHub Pages via artifacts.

## Do NOT

- Add unnecessary JavaScript
- Override Pico CSS without strong reason
- Use non-semantic HTML
- Add tracking beyond GoatCounter
- Create complex build pipelines
- Add web fonts (use system font stack)
