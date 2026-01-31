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

**Zola** (https://getzola.org)
- Version: 0.19.x or latest
- Language: Rust
- Template engine: Tera (Jinja2-like)
- Markdown: CommonMark + GFM extensions

**Why Zola:**
- Single binary, no dependencies
- Fastest build times among SSGs
- Built-in syntax highlighting (syntect)
- Built-in Sass compilation
- Built-in search index generation
- Native GitHub Pages support

### 2.2 Frontend

**CSS Framework: Pico CSS**
- Classless CSS framework
- Built-in dark mode support
- Semantic HTML styling
- ~10KB minified
- No build step required

**Custom CSS:**
- Minimal overrides in `sass/custom.scss`
- CSS custom properties for theming
- System font stack (no web fonts)

**JavaScript:**
- Minimal, only for:
  - Search functionality (Zola-generated index)
  - Giscus comments widget
  - GoatCounter analytics snippet
  - Dark mode toggle (if not CSS-only)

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

**Implementation:** Zola's built-in syntect
- Server-side rendering (zero JS)
- Theme: TBD (should support dark/light mode)
- Line numbers: Optional per code block
- Language detection: Automatic from fence markers

**Supported languages:** All syntect/TextMate grammars including:
- Rust, Python, JavaScript, TypeScript
- Go, Java, C, C++
- Shell/Bash, YAML, TOML, JSON
- HTML, CSS, SQL, Markdown

### 3.2 Dark/Light Mode

**Implementation:** CSS-based
- Default: Follow system preference (`prefers-color-scheme`)
- Manual toggle: Persist in localStorage
- Transitions: Smooth color transitions

### 3.3 RSS Feed

**Implementation:** Zola built-in
- Format: Atom 1.0 (recommended) or RSS 2.0
- Location: `/atom.xml` or `/rss.xml`
- Include: Full post content

### 3.4 Taxonomies

**Tags:**
- URL structure: `/tags/{tag-name}/`
- Display: Tag cloud or list on posts
- Archive: Dedicated tags index page

### 3.5 Search

**Implementation:** Zola built-in search
- Index: JSON generated at build time
- Frontend: Minimal JS search widget
- Scope: Blog posts content and titles

### 3.6 Comments (Giscus)

**Configuration:**
- Repository: michaldabrowski/michaldabrowski.github.io
- Mapping: pathname
- Category: Announcements or dedicated
- Theme: Match site theme (light/dark)
- Lazy loading: Enabled

### 3.7 Analytics (GoatCounter)

**Setup:**
- Dashboard: dabrowski.goatcounter.com
- Privacy: No cookies, GDPR-compliant
- Script: Async loading

## 4. Content Structure

### 4.1 Pages

| Page | Path | Description |
|------|------|-------------|
| Home | `/` | Recent posts + intro |
| Blog | `/blog/` | All posts chronologically |
| About | `/about/` | Author bio |
| Contact | `/contact/` | Social links |
| Tags | `/tags/` | All tags |
| 404 | `/404.html` | Custom not found |

### 4.2 Blog Post Structure

```
content/blog/
├── _index.md           # Section configuration
├── 2026-01-31-first-post.md
├── 2026-02-15-another-post/
│   ├── index.md        # Post content
│   └── image.png       # Co-located asset
```

### 4.3 Frontmatter Schema

```toml
+++
title = "Required: Post title"
date = 2026-01-31                    # Required
updated = 2026-02-01                 # Optional
description = "SEO description"      # Required
draft = false                        # Optional, default false

[taxonomies]
tags = ["tag1", "tag2"]              # Required

[extra]
toc = true                           # Optional: table of contents
math = false                         # Optional: KaTeX support
+++
```

## 5. Design Guidelines

### 5.1 Principles

- **Minimalism:** Content first, minimal UI chrome
- **Readability:** Optimal line length (~65ch), proper spacing
- **Performance:** Sub-second loads, no layout shifts
- **Accessibility:** Semantic HTML, sufficient contrast

### 5.2 Typography

- **Prose:** System font stack
- **Code:** System monospace stack
- **Base size:** 16px (1rem)
- **Line height:** 1.5-1.6

### 5.3 Colors

Pico CSS defaults with minimal customization:
- Light: White background, dark text
- Dark: Dark background, light text
- Accent: Single brand color for links

### 5.4 Layout

- **Max width:** 768px for content
- **Responsive:** Mobile-first
- **Header:** Site title + minimal navigation
- **Footer:** Copyright + social links

## 6. Performance Targets

| Metric | Target |
|--------|--------|
| First Contentful Paint | < 1.0s |
| Largest Contentful Paint | < 1.5s |
| Time to Interactive | < 1.5s |
| Total Page Size | < 100KB |
| Lighthouse Score | 95+ |

## 7. SEO

- Semantic HTML5
- Meta descriptions on all pages
- Open Graph tags
- Twitter Card tags
- Sitemap.xml (Zola built-in)
- robots.txt

## 8. Deployment Pipeline

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: taiki-e/install-action@zola
      - run: zola build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./public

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
- Reading time estimates
- Related posts
- Series/Collections support
