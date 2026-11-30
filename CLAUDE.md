# Claude Code Instructions

This file contains project-specific instructions for Claude Code when working with this Hugo blog.

## Project Overview

This is a personal blog built with Hugo using the Typo theme (`themes/typo`, git submodule). The old Hello Friend NG submodule is still in `themes/` but unused.

## Key Directories

- `content/`: Blog content in Markdown format
  - `content/posts/`: Blog posts
  - `content/about.md`: About page
- `static/`: Static assets (images, files) served directly
- `themes/typo/`: Hugo theme (Typo)
- `layouts/`: Overrides of Typo templates (home, list, single, header, head) and custom shortcodes
- `layouts/partials/entry-row.html`: Compact list row shared by home and section lists
- `assets/css/custom.css`: Site CSS on top of Typo (accent: teal light / burnt orange dark, home, TL;BR)
- `layouts/shortcodes/`: Custom Hugo shortcodes
- `hugo.toml`: Hugo configuration file

## Important Notes

### Images
- Place images in `static/` folder for direct serving
- Reference images in markdown as `/filename.png`
- Do NOT use `assets/` folder for simple image display - use `static/` instead

### HTML in Markdown
- HTML rendering is enabled via `[markup.goldmark.renderer] unsafe = true` in hugo.toml
- You can use inline HTML and CSS for custom layouts

### Author Byline
- Use 48px circular avatar for author bylines in posts
- Template:
```html
<div style="display: flex; align-items: center; gap: 12px; margin-bottom: 20px;">
  <img src="/avatar.png" alt="Leonardo Dev Vinci" style="width: 48px; height: 48px; border-radius: 50%; object-fit: cover;">
  <strong style="font-size: 1.1em;">Leonardo Dev Vinci</strong>
</div>
```

### Date
- If there is date in the file. Change the date to current time and date after finishing changes.
- Omit time - use only date

### Theme Features
- Menu is `[[params.menu]]` in `hugo.toml` (no "/" prefix, rendered by `layouts/partials/header.html`)
- Home (`layouts/_default/home.html`): intro, a hero card for the newest item (TL;BR issue or blog post), then all other items newest first
- A post's optional `cover = "/image.png"` front matter shows as the hero image when it is the newest item
- Favicon is one Literata "b" file, `static/favicon-b.png` (192px), linked from `layouts/partials/head.html` on every page; `static/favicon.ico` is the root fallback. Keep the unlinked `favicon-16x16.png`/`favicon-32x32.png` b copies: they shadow the theme's "t" files
- Social preview cards (dark, 1200x630) are generated at build time by `layouts/partials/head/og-image.html` from `assets/og/` (base image + OFL fonts). A page with `images = ["/x.png"]` front matter uses that image instead

## Building and Testing

```bash
hugo server      # Start development server
hugo            # Build static site to public/
```

## Contact Information

- Email: martin@blishtan.com
- Instagram: @leonardo.dev.vinci
