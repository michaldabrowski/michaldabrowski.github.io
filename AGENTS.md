# Blog dabrowski.io - Agent Instructions

## Project Overview

This is a minimalist developer blog built with Jekyll and the Chirpy theme, hosted on GitHub Pages at dabrowski.io.

For detailed technical specifications, see: @./SPECIFICATIONS.md

## Tech Stack

| Component | Technology |
|-----------|------------|
| Static Site Generator | Jekyll (Ruby) |
| Theme | Chirpy Jekyll Theme (gem-based, v7.4+) |
| Hosting | GitHub Pages |
| Comments | Giscus (GitHub Discussions) |
| Analytics | GoatCounter |
| Domain | dabrowski.io |

## Project Structure

```
.
├── _config.yml           # Jekyll configuration
├── _data/                # Data files (contact.yml, share.yml)
├── _plugins/             # Jekyll plugins (posts-lastmod-hook.rb)
├── _posts/               # Blog posts (YYYY-MM-DD-title.md)
├── _tabs/                # Sidebar pages (about, archives, categories, tags)
├── assets/
│   ├── css/              # Custom CSS overrides
│   ├── img/              # Images and favicons
│   ├── js/               # JavaScript overrides
│   └── lib/              # Chirpy static assets (git submodule)
├── tools/                # Helper scripts (run.sh)
├── .github/workflows/    # GitHub Actions CI/CD
├── Gemfile               # Ruby dependencies
├── index.html            # Homepage (layout: home)
├── CNAME                 # Custom domain: dabrowski.io
├── AGENTS.md             # This file
└── SPECIFICATIONS.md     # Technical specifications
```

## Development Commands

```bash
# Install Ruby dependencies
bundle install

# Development server with live reload
bundle exec jekyll serve -l

# Development server (alternative via helper script)
bash tools/run.sh

# Build for production
JEKYLL_ENV=production bundle exec jekyll build

# Build and test
bundle exec jekyll b && bundle exec htmlproofer _site --disable-external
```

## Content Guidelines

- All content in English
- Blog posts in `_posts/` as Markdown files with `YYYY-MM-DD-title.md` naming
- Use YAML frontmatter for metadata
- Code blocks with language specifier for syntax highlighting
- Images for posts go in `assets/img/posts/`

## Frontmatter Template

```yaml
---
title: "Post Title"
date: 2026-01-31
description: "Brief description for SEO"
categories: [Category]
tags: [tag1, tag2]
toc: true
---
```

## Styling Rules

- Rely on Chirpy theme defaults (Bootstrap-based)
- Custom CSS overrides only in `assets/css/jekyll-theme-chirpy.scss`
- Dark/light mode toggle built into Chirpy sidebar
- Minimal JavaScript - theme handles search, TOC, dark mode, PWA

## Deployment

Automatic via GitHub Actions on push to `master` branch.
- Jekyll builds with `JEKYLL_ENV=production`
- HTML is validated with `htmlproofer`
- Output deploys to GitHub Pages via artifacts

## Do NOT

- Add unnecessary JavaScript beyond what Chirpy provides
- Override Chirpy theme styles without strong reason
- Use non-semantic HTML
- Add tracking beyond GoatCounter
- Create complex build pipelines
- Add web fonts (use system font stack via Chirpy)
- Modify files in `assets/lib/` (managed by git submodule)
