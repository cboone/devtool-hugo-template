# Hugo Conversion Plan: LaunchKit Template

## Overview

This document outlines the plan to convert the LaunchKit static HTML landing page template into a Hugo theme/site structure. The goal is to eliminate HTML duplication, enable content management through Markdown, and provide a flexible theming system.

---

## Phase 1: Project Structure Setup

### 1.1 Create Hugo Directory Structure

```
devtool-hugo-template/
├── hugo.toml                    # Main configuration
├── content/                     # Markdown content
│   ├── _index.md               # Homepage content
│   ├── pricing.md              # Pricing page content
│   └── licenses.md             # Licenses page content
├── layouts/                     # Templates
│   ├── _default/
│   │   ├── baseof.html         # Base template (replaces duplicated HTML)
│   │   ├── single.html         # Single page layout
│   │   └── list.html           # List layout (if needed)
│   ├── index.html              # Homepage template
│   ├── partials/               # Reusable components
│   │   ├── head.html           # <head> section
│   │   ├── header.html         # Site header/nav
│   │   ├── footer.html         # Site footer
│   │   ├── hero.html           # Hero section
│   │   ├── social-proof.html   # Client logos
│   │   ├── features.html       # Feature grid sections
│   │   ├── icon-cards.html     # Icon card containers
│   │   ├── faq.html            # FAQ accordion
│   │   ├── code-block.html     # Code showcase
│   │   ├── cta.html            # CTA sections
│   │   └── pricing-cards.html  # Pricing cards component
│   └── shortcodes/             # Content shortcodes
│       ├── button.html
│       ├── button-group.html
│       ├── feature-card.html
│       ├── icon-card.html
│       └── faq-item.html
├── static/                      # Static assets (copied as-is)
│   ├── fonts/
│   ├── images/
│   └── vendor/
├── assets/                      # Processed assets (Hugo Pipes)
│   ├── css/
│   │   ├── index.css
│   │   ├── tablet.css
│   │   ├── mobile.css
│   │   └── pricing.css
│   └── js/
│       ├── main.js
│       └── pricing.js
└── data/                        # Structured data
    ├── navigation.yaml         # Nav menu items
    ├── clients.yaml            # Client logo data
    └── pricing.yaml            # Pricing tiers data
```

### 1.2 Tasks

- [ ] Initialize Hugo project structure
- [ ] Create `hugo.toml` configuration file
- [ ] Set up directory structure for layouts, content, static, assets, and data

---

## Phase 2: Configuration

### 2.1 Main Configuration (`hugo.toml`)

```toml
baseURL = "https://example.com/"
languageCode = "en-us"
title = "LaunchKit"

[params]
  description = "Free landing page template for developer tools"
  themeHue = 250
  themeSaturation = 1.0
  themeContrast = 1.0
  defaultTheme = "light"  # or "dark"

  # Social/meta
  socialImage = "/images/social-image.png"

  # GitHub integration
  githubRepo = ""
  showGitHubStars = true

[params.hero]
  # Configurable hero content

[params.footer]
  # Footer configuration

[menu]
  [[menu.main]]
    name = "Pricing"
    url = "/pricing/"
    weight = 1
  [[menu.main]]
    name = "Docs"
    url = "/docs/"
    weight = 2
  # etc.
```

### 2.2 Tasks

- [ ] Create `hugo.toml` with site configuration
- [ ] Define theme parameters (colors, typography settings)
- [ ] Configure menu structure
- [ ] Set up build options (minification, asset fingerprinting)

---

## Phase 3: Base Template & Partials

### 3.1 Base Template (`layouts/_default/baseof.html`)

Extract the common HTML structure:
- DOCTYPE, html element with theme class
- Head section (meta tags, CSS links, font preloads)
- Body wrapper
- Header/navigation
- Main content block
- Footer
- JavaScript includes

### 3.2 Partials to Create

| Partial | Source | Purpose |
|---------|--------|---------|
| `head.html` | `<head>` from all pages | Meta tags, CSS, fonts |
| `header.html` | `.header` section | Navigation bar |
| `footer.html` | `.footer` section | Site footer |
| `hero.html` | `.hero` section | Homepage hero |
| `social-proof.html` | `.social-proof` | Client logos |
| `features.html` | `.features-*` sections | Feature showcases |
| `icon-cards.html` | `.icon-cards` | Icon card grids |
| `faq.html` | `.faq` section | FAQ accordion |
| `code-block.html` | `.code-block` | Code display |
| `cta.html` | `.cta` section | Call-to-action |
| `pricing-cards.html` | `.pricing-cards` | Pricing grid |

### 3.3 Template Variables to Support

```go
{{ .Site.Params.themeHue }}
{{ .Site.Params.defaultTheme }}
{{ .Title }}
{{ .Description }}
{{ .Content }}
{{ range .Site.Menus.main }}
{{ with .Site.Data.clients }}
```

### 3.4 Tasks

- [ ] Create `baseof.html` with block definitions
- [ ] Extract and create each partial listed above
- [ ] Add Hugo template logic for dynamic content
- [ ] Implement theme class switching based on config
- [ ] Add CSS variable injection for theme customization

---

## Phase 4: Asset Pipeline

### 4.1 CSS Processing

Move CSS files to `assets/css/` for Hugo Pipes processing:
- Enable CSS minification in production
- Add fingerprinting for cache busting
- Consider PostCSS integration for future enhancements

```go
{{ $styles := resources.Get "css/index.css" }}
{{ $styles = $styles | minify | fingerprint }}
<link rel="stylesheet" href="{{ $styles.RelPermalink }}">
```

### 4.2 JavaScript Processing

Move JS files to `assets/js/`:
- Minify in production
- Fingerprint for cache busting
- Conditional loading (pricing.js only on pricing page)

### 4.3 Static Assets

Keep in `static/` folder (copied as-is):
- `fonts/` - Web fonts
- `images/` - All images
- `vendor/` - Font Awesome (or consider moving to assets)

### 4.4 Tasks

- [ ] Move CSS files to `assets/css/`
- [ ] Move JS files to `assets/js/`
- [ ] Move fonts, images, vendor to `static/`
- [ ] Create asset loading partial with Hugo Pipes
- [ ] Implement conditional CSS loading (pricing.css)
- [ ] Add production minification configuration

---

## Phase 5: Data Files

### 5.1 Navigation (`data/navigation.yaml`)

```yaml
main:
  - name: Pricing
    url: /pricing/
  - name: Docs
    url: /docs/
  - name: Blog
    url: /blog/
  - name: Careers
    url: /careers/

buttons:
  - name: Sign In
    url: /sign-in/
    style: ghost
  - name: Sign Up
    url: /sign-up/
    style: primary
```

### 5.2 Clients (`data/clients.yaml`)

```yaml
- name: Client 1
  logo: /images/logo-1.png
  url: https://example.com
- name: Client 2
  logo: /images/logo-2.png
  url: https://example.com
# etc.
```

### 5.3 Pricing (`data/pricing.yaml`)

```yaml
toggle:
  monthly: Monthly
  yearly: Yearly
  yearlySavings: "2 months free"

tiers:
  - name: Free
    monthlyPrice: 0
    yearlyPrice: 0
    description: "For individuals and small teams"
    features:
      - "Feature 1"
      - "Feature 2"
    cta:
      text: "Get Started"
      url: /sign-up/
      style: secondary
  # etc.
```

### 5.4 Tasks

- [ ] Create `data/navigation.yaml`
- [ ] Create `data/clients.yaml`
- [ ] Create `data/pricing.yaml`
- [ ] Update partials to read from data files
- [ ] Add fallback handling for missing data

---

## Phase 6: Content Pages

### 6.1 Homepage (`content/_index.md`)

```yaml
---
title: "Product Name"
description: "Your product description"
hero:
  eyebrow: "Announcement text"
  heading: "Main headline"
  description: "Supporting description"
  image: /images/placeholder-hero.png
  cta:
    - text: "Primary CTA"
      url: /sign-up/
      style: primary
    - text: "Secondary CTA"
      url: /docs/
      style: secondary

features:
  - section: "feature-showcase-1"
    # ... feature data

faq:
  - question: "Question 1?"
    answer: "Answer 1"
  # etc.
---
```

### 6.2 Pricing Page (`content/pricing.md`)

```yaml
---
title: "Pricing"
description: "Choose the plan that's right for you"
layout: pricing
---
```

### 6.3 Licenses Page (`content/licenses.md`)

```yaml
---
title: "Licenses"
description: "Third-party licenses and attributions"
layout: licenses
---

Content about licenses...
```

### 6.4 Tasks

- [ ] Create `content/_index.md` with homepage front matter
- [ ] Create `content/pricing.md` with pricing layout
- [ ] Create `content/licenses.md`
- [ ] Define front matter schema for each page type
- [ ] Extract hardcoded content to front matter

---

## Phase 7: Shortcodes

### 7.1 Button Shortcode

```go
{{/* layouts/shortcodes/button.html */}}
{{< button text="Click Me" url="/path/" style="primary" >}}
```

### 7.2 Feature Card Shortcode

```go
{{< feature-card
    title="Feature Title"
    description="Description"
    image="/images/feature.png"
>}}
```

### 7.3 FAQ Item Shortcode

```go
{{< faq-item question="Question?" >}}
Answer content here with **markdown** support.
{{< /faq-item >}}
```

### 7.4 Icon Card Shortcode

```go
{{< icon-card icon="fa-rocket" title="Title" >}}
Description text
{{< /icon-card >}}
```

### 7.5 Tasks

- [ ] Create button shortcode
- [ ] Create button-group shortcode
- [ ] Create feature-card shortcode
- [ ] Create icon-card shortcode
- [ ] Create faq-item shortcode
- [ ] Document shortcode usage

---

## Phase 8: Page-Specific Layouts

### 8.1 Pricing Layout (`layouts/pricing/single.html`)

```go
{{ define "main" }}
  {{ partial "pricing-cards.html" . }}
{{ end }}

{{ define "scripts" }}
  {{ $pricing := resources.Get "js/pricing.js" | minify }}
  <script src="{{ $pricing.RelPermalink }}"></script>
{{ end }}
```

### 8.2 Licenses Layout (`layouts/licenses/single.html`)

Simple content layout for the licenses page.

### 8.3 Tasks

- [ ] Create pricing page layout
- [ ] Create licenses page layout
- [ ] Add conditional script loading
- [ ] Add conditional CSS loading

---

## Phase 9: Theme Customization

### 9.1 CSS Variable Injection

Create a partial that injects CSS variables from Hugo config:

```go
{{/* layouts/partials/theme-vars.html */}}
<style>
  :root {
    --theme-hue: {{ .Site.Params.themeHue | default 250 }};
    --theme-saturation: {{ .Site.Params.themeSaturation | default 1.0 }};
    --theme-contrast: {{ .Site.Params.themeContrast | default 1.0 }};
  }
</style>
```

### 9.2 Theme Toggle Support

Add JavaScript for runtime theme switching with localStorage persistence.

### 9.3 Tasks

- [ ] Create theme variables partial
- [ ] Implement config-driven theme customization
- [ ] Add theme toggle JavaScript (optional enhancement)
- [ ] Document theme customization options

---

## Phase 10: Testing & Documentation

### 10.1 Testing

- [ ] Verify all pages render correctly
- [ ] Test responsive breakpoints
- [ ] Validate dark/light theme switching
- [ ] Check all links and navigation
- [ ] Test pricing toggle functionality
- [ ] Verify asset loading (fonts, images, icons)
- [ ] Performance comparison with original

### 10.2 Documentation

- [ ] Update README.md with Hugo setup instructions
- [ ] Document configuration options
- [ ] Create shortcode usage guide
- [ ] Add content editing guide
- [ ] Include deployment instructions (Netlify, Vercel, etc.)

---

## Implementation Order

1. **Phase 1-2**: Project structure and configuration (foundation)
2. **Phase 3**: Base template and partials (eliminate duplication)
3. **Phase 4**: Asset pipeline (CSS/JS handling)
4. **Phase 5**: Data files (structured content)
5. **Phase 6**: Content pages (front matter and markdown)
6. **Phase 7**: Shortcodes (content flexibility)
7. **Phase 8**: Page-specific layouts
8. **Phase 9**: Theme customization
9. **Phase 10**: Testing and documentation

---

## Estimated Complexity

| Phase | Complexity | Notes |
|-------|------------|-------|
| 1-2 | Low | Standard Hugo setup |
| 3 | Medium | Main conversion work |
| 4 | Low | Straightforward asset moves |
| 5 | Low | YAML data extraction |
| 6 | Medium | Content structure decisions |
| 7 | Medium | Shortcode design |
| 8 | Low | Simple layout variations |
| 9 | Low | CSS variable injection |
| 10 | Medium | Thorough testing needed |

---

## Benefits After Conversion

1. **No HTML Duplication**: Header, footer, nav defined once
2. **Content Separation**: Markdown files for easy editing
3. **Data-Driven**: YAML files for structured content (clients, pricing, nav)
4. **Theme Customization**: Config-driven colors and settings
5. **Asset Optimization**: Minification and fingerprinting built-in
6. **Faster Development**: Shortcodes for common patterns
7. **Easy Deployment**: Works with Netlify, Vercel, GitHub Pages
8. **Future Extensibility**: Easy to add blog, docs, or other sections

---

## Open Questions for Review

1. **Theme vs Site**: Should this be packaged as a Hugo theme (installable via module) or a complete site template?
2. **Content Depth**: How much content should be in front matter vs data files vs markdown body?
3. **Shortcode Granularity**: Should we have many small shortcodes or fewer comprehensive ones?
4. **JavaScript Approach**: Keep vanilla JS or consider Alpine.js for enhanced interactivity?
5. **Build Tool Integration**: Add npm scripts for development workflow?
