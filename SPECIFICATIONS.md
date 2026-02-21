# Blog dabrowski.io - Technical Specifications

## 1. Project Goals

Create a minimalist developer blog with:
- Fast loading times (<1s)
- Clean, readable typography
- Excellent code presentation
- Zero-friction writing experience
- Privacy-respecting analytics

## 2. Technology Stack

### 2.1 Static Site Generator

**Jekyll** (https://jekyllrb.com)
- Version: latest stable (via Bundler)
- Language: Ruby
- Template engine: Liquid
- Markdown: Kramdown (CommonMark-compatible)

**Theme: Chirpy** (https://github.com/cotes2020/jekyll-theme-chirpy)
- Version: 7.4.x (gem-based via Gemfile)
- Feature-rich, minimal, responsive
- Built-in dark mode, search, TOC, PWA, archives, categories, tags

**Why Jekyll + Chirpy:**
- Most widely adopted static site generator for GitHub Pages
- Chirpy is a mature, feature-rich theme for technical writing (9.8k+ stars)
- Gem-based theme installation for easy upgrades
- Built-in support for Giscus comments, GoatCounter analytics
- Server-side syntax highlighting via Rouge
- PWA support out of the box
- Excellent SEO defaults

### 2.2 Frontend

**CSS Framework: Bootstrap** (via Chirpy theme)
- Responsive grid system
- Dark/light mode with sidebar toggle
- Chirpy's custom SCSS built on Bootstrap

**Custom CSS:**
- Optional overrides in `assets/css/jekyll-theme-chirpy.scss`
- System font stack (no web fonts)

**JavaScript:**
- Chirpy bundles JS for:
  - Built-in search (client-side)
  - Table of Contents (scroll spy)
  - Dark mode toggle
  - PWA service worker
  - Clipboard copy for code blocks
  - Lazy loading
- External JS only for:
  - Giscus comments widget
  - GoatCounter analytics snippet
  - MathJax/KaTeX (optional, per-post)
  - Mermaid diagrams (optional, per-post)

### 2.3 Hosting

**GitHub Pages**
- Repository: michaldabrowski.github.io
- Custom domain: dabrowski.io (CNAME configured)
- HTTPS: Automatic via Let's Encrypt
- Deployment: GitHub Actions

### 2.4 External Services

| Service | Purpose | Integration |
|---------|---------|-------------|
| Giscus | Comments | JS widget + GitHub Discussions |
| GoatCounter | Analytics | Single script tag |

## 3. Features Specification

### 3.1 Syntax Highlighting

**Implementation:** Rouge (server-side, via Kramdown)
- Server-side rendering (zero JS overhead)
- Line numbers: Enabled for code blocks
- Language detection: From fence markers
- Theme: Chirpy's built-in light/dark syntax theme

**Supported languages:** All Rouge grammars including:
- Rust, Python, JavaScript, TypeScript
- Go, Java, C, C++
- Shell/Bash, YAML, TOML, JSON
- HTML, CSS, SQL, Markdown, Ruby

### 3.2 Dark/Light Mode

**Implementation:** Chirpy built-in
- Default: Follow system preference (`prefers-color-scheme`)
- Manual toggle: Sidebar button, persists in localStorage
- Transitions: Smooth color transitions
- All components (syntax highlighting, Giscus, etc.) respect theme

### 3.3 RSS/Atom Feed

**Implementation:** Jekyll Feed plugin (bundled with Chirpy)
- Format: Atom
- Location: `/feed.xml`
- Include: Full post content

### 3.4 Taxonomies

**Tags:**
- URL structure: `/tags/{tag-name}/`
- Display: Tag cloud in sidebar, tags on posts
- Archive: Dedicated tags page (`_tabs/tags.md`)

**Categories:**
- URL structure: `/categories/{category-name}/`
- Hierarchical categories supported
- Archive: Dedicated categories page (`_tabs/categories.md`)

### 3.5 Search

**Implementation:** Chirpy built-in (client-side)
- Index: JSON generated at build time
- Frontend: Built-in search modal with keyboard shortcut
- Scope: Post titles, content, tags, categories

### 3.6 Archives

**Implementation:** Chirpy built-in
- Chronological list of all posts
- Grouped by year
- Dedicated archives page (`_tabs/archives.md`)

### 3.7 Comments (Giscus)

**Configuration:**
- Repository: michaldabrowski/michaldabrowski.github.io
- Mapping: pathname
- Category: Announcements
- Theme: Match site theme (light/dark)
- Lazy loading: Enabled
- Provider set in `_config.yml` under `comments.provider: giscus`

### 3.8 Analytics (GoatCounter)

**Setup:**
- Dashboard: mdabrowski.goatcounter.com
- Privacy: No cookies, GDPR-compliant
- Script: Async loading
- Configured in `_config.yml` under `analytics.goatcounter.id`

### 3.9 PWA (Progressive Web App)

**Implementation:** Chirpy built-in
- Installable web app
- Offline cache support
- Service worker for asset caching

### 3.10 Table of Contents

**Implementation:** Chirpy built-in
- Global switch: `toc: true` in `_config.yml`
- Per-post override: `toc: true/false` in frontmatter
- Scroll spy with active section highlighting
- Sidebar TOC on desktop, collapsible on mobile

### 3.11 Mathematical Expressions (Optional)

**Implementation:** MathJax or KaTeX (via Chirpy)
- Enabled per-post with `math: true` in frontmatter
- Inline and display math supported

### 3.12 Mermaid Diagrams (Optional)

**Implementation:** Mermaid.js (via Chirpy)
- Enabled per-post with `mermaid: true` in frontmatter
- Flowcharts, sequence diagrams, Gantt charts, etc.

## 4. Content Structure

### 4.1 Pages

| Page | Path | Description |
|------|------|-------------|
| Home | `/` | Recent posts (paginated) |
| Categories | `/categories/` | All categories |
| Tags | `/tags/` | All tags |
| Archives | `/archives/` | Chronological post list |
| About | `/about/` | Author bio |
| 404 | `/404.html` | Custom not found (theme built-in) |

### 4.2 Blog Post Structure

```
_posts/
├── 2026-01-31-first-post.md
├── 2026-02-15-another-post.md
```

Post assets (images, etc.) go in:
```
assets/img/posts/
├── 2026-01-31-first-post/
│   └── image.png
```

### 4.3 Frontmatter Schema

```yaml
---
title: "Required: Post title"
date: 2026-01-31                    # Required
description: "SEO description"      # Required
categories: [Category, Subcategory] # Required
tags: [tag1, tag2]                  # Required
toc: true                           # Optional, default true
comments: true                      # Optional, default true
math: false                         # Optional, enable MathJax/KaTeX
mermaid: false                      # Optional, enable Mermaid diagrams
pin: false                          # Optional, pin post to home page
image:                              # Optional, post preview image
  path: /assets/img/posts/image.png
  alt: "Image description"
---
```

## 5. Design Guidelines

### 5.1 Principles

- **Minimalism:** Content first, minimal UI chrome
- **Readability:** Optimal line length, proper spacing
- **Performance:** Fast loads, no layout shifts
- **Accessibility:** Semantic HTML, sufficient contrast

### 5.2 Typography

- **Prose:** System font stack (via Chirpy/Bootstrap)
- **Code:** System monospace stack
- **Base size:** Theme defaults
- **Line height:** Theme defaults (~1.5-1.6)

### 5.3 Colors

Chirpy theme defaults:
- Light: Clean white background, dark text
- Dark: Dark background, light text
- Accent: Theme default for links and highlights

### 5.4 Layout

- **Sidebar:** Left sidebar with avatar, title, navigation, social links, dark mode toggle
- **Main content:** Responsive, optimal reading width
- **TOC:** Right sidebar on desktop for posts
- **Responsive:** Mobile-first, sidebar collapses on mobile

## 6. Performance Targets

| Metric | Target |
|--------|--------|
| First Contentful Paint | < 1.0s |
| Largest Contentful Paint | < 1.5s |
| Time to Interactive | < 1.5s |
| Lighthouse Score | 95+ |

## 7. SEO

- Semantic HTML5
- Meta descriptions on all pages
- Open Graph tags (via jekyll-seo-tag, bundled with Chirpy)
- Twitter Card tags
- Sitemap.xml (via jekyll-sitemap, bundled with Chirpy)
- robots.txt (generated by jekyll-sitemap)
- Google Search Console verification (via `_config.yml`)
- Canonical URLs
- Structured data

## 8. Deployment Pipeline

```yaml
# .github/workflows/pages-deploy.yml
name: Build and Deploy

on:
  push:
    branches: [master]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
          submodules: true
      - uses: actions/configure-pages@v4
      - uses: ruby/setup-ruby@v1
        with:
          ruby-version: 3.3
          bundler-cache: true
      - run: bundle exec jekyll b -d "_site"
        env:
          JEKYLL_ENV: "production"
      - run: bundle exec htmlproofer _site --disable-external
      - uses: actions/upload-pages-artifact@v3

  deploy:
    needs: build
    permissions:
      pages: write
      id-token: write
    environment:
      name: github-pages
    runs-on: ubuntu-latest
    steps:
      - uses: actions/deploy-pages@v4
```

## 9. Future Considerations

Features that may be added later:
- Newsletter signup (Buttondown/Substack)
- Projects/Portfolio section
- Resume/CV page
- Custom avatar image
- Custom favicon set
- Reading time estimates (built into Chirpy)
- Related posts
- Series/Collections support
- Pinned posts on homepage
