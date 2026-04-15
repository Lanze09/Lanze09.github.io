# Architecture Guide

> Lanze Avellanoza — Portfolio & Resume Platform  
> Last updated: 2026-04-15

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [High-Level Architecture](#2-high-level-architecture)
3. [Component Architecture](#3-component-architecture)
4. [Data Flow](#4-data-flow)
5. [Frontend Architecture](#5-frontend-architecture)
6. [CSS Architecture](#6-css-architecture)
7. [JavaScript Architecture](#7-javascript-architecture)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Design Decisions & Rationale](#9-design-decisions--rationale)
10. [Performance Considerations](#10-performance-considerations)
11. [Security Considerations](#11-security-considerations)
12. [Future Enhancements](#12-future-enhancements)

---

## 1. System Overview

The platform consists of two independent modules that share source data but produce different outputs:

```
                    ┌─────────────────────────────┐
                    │       SOURCE DATA            │
                    │  (Resume .docx + CV .pptx)   │
                    └──────────┬──────────────────┘
                               │
                 ┌─────────────┴─────────────┐
                 │                           │
                 ▼                           ▼
    ┌────────────────────┐     ┌─────────────────────────┐
    │    CV Builder       │     │    Portfolio Website     │
    │  (Python script)    │     │  (HTML + CSS + JS)       │
    │                     │     │                          │
    │  Input: .docx/.pptx │     │  Served via:             │
    │  Output: .docx      │     │  - GitHub Pages (prod)   │
    │                     │     │  - Flask (dev)            │
    └────────────────────┘     └─────────────────────────┘
              │                            │
              ▼                            ▼
    ┌────────────────────┐     ┌─────────────────────────┐
    │  ATS-Optimized      │     │  https://lanze09.github  │
    │  Resume (.docx)     │     │  .io                     │
    └────────────────────┘     └─────────────────────────┘
```

**Key architectural principle:** Both modules are **stateless** and **independently deployable**. The CV builder is a one-shot script; the portfolio is a static site with no database or server-side state.

---

## 2. High-Level Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                     DEVELOPMENT LAYER                         │
│                                                               │
│  ┌──────────────┐   ┌───────────────┐   ┌────────────────┐  │
│  │  build_       │   │  templates/   │   │  static/       │  │
│  │  resume.py    │   │  index.html   │   │  css/ + js/    │  │
│  │  (python-docx)│   │  (Jinja2)     │   │                │  │
│  └──────┬───────┘   └───────┬───────┘   └───────┬────────┘  │
│         │                   │                     │           │
│         │           ┌───────┴─────────────────────┘           │
│         │           │                                         │
│         │     ┌─────▼──────────┐                              │
│         │     │  Flask Server   │   ← localhost:5000          │
│         │     │  (app.py)       │                              │
│         │     └────────────────┘                              │
└─────────┼────────────────────────────────────────────────────┘
          │
          │         STATIC BUILD STEP
          │         (sed + cp)
          │
┌─────────┼────────────────────────────────────────────────────┐
│         │            PRODUCTION LAYER                         │
│         │                                                     │
│         ▼           ┌──────────────────────────────────┐     │
│  ┌──────────────┐   │  dist/                            │     │
│  │  .docx        │   │  ├── index.html (pure HTML)      │     │
│  │  Resume       │   │  ├── css/style.css               │     │
│  │  (download)   │   │  └── js/script.js                │     │
│  └──────────────┘   └──────────────┬───────────────────┘     │
│                                     │                         │
│                              ┌──────▼───────────┐            │
│                              │  GitHub Pages     │            │
│                              │  (CDN + HTTPS)    │            │
│                              │                   │            │
│                              │  lanze09.github   │            │
│                              │  .io              │            │
│                              └──────────────────┘            │
└──────────────────────────────────────────────────────────────┘
```

---

## 3. Component Architecture

### 3.1 CV Builder Component

```
┌─────────────────────────────────────────┐
│            build_resume.py               │
│                                          │
│  ┌────────────────┐  ┌───────────────┐  │
│  │ Helper Layer    │  │ Content Layer │  │
│  │                 │  │               │  │
│  │ set_font()      │  │ Contact info  │  │
│  │ add_section_    │  │ Summary       │  │
│  │   header()      │  │ Skills        │  │
│  │ add_bullet()    │  │ Experience    │  │
│  │ add_experience_ │  │ Education     │  │
│  │   header()      │  │ Certs         │  │
│  │                 │  │ Projects      │  │
│  └────────┬───────┘  └───────┬───────┘  │
│           │                   │          │
│           └───────┬───────────┘          │
│                   ▼                      │
│          ┌─────────────────┐             │
│          │  python-docx    │             │
│          │  Document API   │             │
│          └────────┬────────┘             │
│                   ▼                      │
│          ┌─────────────────┐             │
│          │ .docx output    │             │
│          └─────────────────┘             │
└─────────────────────────────────────────┘
```

**Architecture pattern:** Procedural script with helper functions. No classes — appropriate for a single-purpose generator.

### 3.2 Portfolio Website Component

```
┌───────────────────────────────────────────────────────────────┐
│                      PORTFOLIO SITE                            │
│                                                                │
│  ┌─────────────────────────────────────────────────────────┐  │
│  │                     index.html                           │  │
│  │                                                          │  │
│  │  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐│  │
│  │  │ Hero │ │About │ │Skills│ │ Exp  │ │ Proj │ │Contact││  │
│  │  └──────┘ └──────┘ └──────┘ └──────┘ └──────┘ └──────┘│  │
│  │                                                          │  │
│  └──────────────────────────┬──────────────────────────────┘  │
│                              │                                 │
│          ┌───────────────────┼────────────────────┐           │
│          │                   │                    │           │
│          ▼                   ▼                    ▼           │
│  ┌──────────────┐   ┌──────────────┐    ┌──────────────┐    │
│  │  style.css    │   │  script.js   │    │  Google Fonts │    │
│  │               │   │              │    │  (CDN)        │    │
│  │  21 sections  │   │  7 modules   │    │  Space Grotesk│    │
│  │  ~28 KB       │   │  ~7 KB       │    │  Inter        │    │
│  └──────────────┘   └──────────────┘    └──────────────┘    │
│                                                                │
└───────────────────────────────────────────────────────────────┘
```

---

## 4. Data Flow

### 4.1 Resume Build Flow

```
  Source .docx ──► python-docx     Source .pptx ──► python-pptx
  (extract text)   reads content   (extract text)   reads slides
        │                                  │
        └──────────┬───────────────────────┘
                   ▼
          Content merged & curated
          (manual curation step)
                   │
                   ▼
          build_resume.py
          (constructs document)
                   │
                   ▼
          Lanze_Avellanoza_Resume.docx
          (formatted Harvard-style output)
```

### 4.2 Portfolio Request Flow (GitHub Pages)

```
  User Browser
       │
       │  GET https://lanze09.github.io/
       ▼
  GitHub CDN (Fastly)
       │
       │  Serves static files from main branch
       ▼
  ┌─ index.html loaded ──────────────────────────────────────┐
  │                                                           │
  │  1. Browser parses HTML                                   │
  │  2. Fetches css/style.css         ◄── parallel           │
  │  3. Fetches Google Fonts          ◄── parallel            │
  │  4. Fetches js/script.js          ◄── deferred            │
  │  5. DOMContentLoaded fires                                │
  │  6. script.js initializes 7 modules                      │
  │  7. IntersectionObservers begin watching                  │
  │  8. Typing effect starts (800ms delay)                    │
  │                                                           │
  └───────────────────────────────────────────────────────────┘
```

### 4.3 Portfolio Request Flow (Flask Dev Server)

```
  Browser
     │
     │  GET http://localhost:5000/
     ▼
  Flask (app.py)
     │
     │  render_template("index.html")
     ▼
  Jinja2 Engine
     │
     │  Resolves {{ url_for('static', ...) }}
     │  → /static/css/style.css
     │  → /static/js/script.js
     ▼
  Response: rendered HTML
     │
  Browser fetches static assets
     │  GET /static/css/style.css
     │  GET /static/js/script.js
     ▼
  Fully rendered page
```

---

## 5. Frontend Architecture

### Section Component Pattern

Every section follows a consistent structure:

```html
<section class="section [section--alt]" id="sectionId">
  <div class="container">
    <span class="section-label reveal">Label Text</span>
    <h2 class="section-title reveal">Title</h2>
    <!-- Section-specific content -->
  </div>
</section>
```

- `section--alt` alternates background color for visual rhythm
- `container` constrains width and centers content
- `reveal` class enables scroll-triggered entrance animation
- Consistent spacing via `.section` padding

### Responsive Strategy

```
Desktop (>900px)                 Tablet (≤900px)        Mobile (≤768px)
┌──────────────────────┐        ┌───────────────┐      ┌──────────┐
│ ┌──────┐ ┌────────┐ │        │ ┌───────────┐ │      │ ┌──────┐ │
│ │Avatar│ │Bio text │ │   →    │ │  Avatar   │ │  →   │ │Avatar│ │
│ └──────┘ └────────┘ │        │ └───────────┘ │      │ └──────┘ │
│                      │        │ ┌───────────┐ │      │ ┌──────┐ │
│                      │        │ │ Bio text  │ │      │ │ Bio  │ │
│                      │        │ └───────────┘ │      │ └──────┘ │
└──────────────────────┘        └───────────────┘      └──────────┘

┌────┬────┬────┬────┐          ┌────┬────┐             ┌────┬────┐
│Stat│Stat│Stat│Stat│     →    │Stat│Stat│      →      │Stat│Stat│
└────┴────┴────┴────┘          │Stat│Stat│             │Stat│Stat│
     4 columns                  └────┴────┘             └────┴────┘
                                 2 columns               2 columns
```

Breakpoints: `900px` (grid collapse), `768px` (nav switch), `480px` (buttons stack).

---

## 6. CSS Architecture

### Design Token System

All visual properties are defined as CSS custom properties in `:root`. This creates a single source of truth:

```
:root (tokens)
    │
    ├── Colors → backgrounds, text, borders, accents
    ├── Spacing → border-radius
    ├── Motion → transition timing function
    └── Typography → font families
```

### Naming Convention

The project uses **BEM-influenced** naming:

```
.component                     →  .skill-card
.component__element            →  .skill-card__title
.component--modifier           →  .skill-card__icon--ai
.component.state               →  .navbar.scrolled
```

### Specificity Strategy

```
Low specificity ──────────────────────────── High specificity

CSS variables  →  Element selectors  →  Class selectors  →  State classes
(:root)           (body, a, ul)         (.nav-link)          (.nav-link.active)
```

No `!important` used anywhere. No ID selectors for styling.

---

## 7. JavaScript Architecture

### Module Initialization Pattern

```
DOMContentLoaded
       │
       ├── initNavigation()      ← Scroll handling, menu, smooth scroll
       ├── initTypingEffect()    ← Hero subtitle typing animation
       ├── initScrollReveal()    ← IntersectionObserver for .reveal elements
       ├── initCounters()        ← IntersectionObserver for stat numbers
       ├── initScrollProgress()  ← Scroll event → progress bar width
       ├── initBackToTop()       ← Scroll event → button visibility
       └── initContactForm()     ← Form submit handler
```

Each module is a self-contained function with:
- Own DOM queries
- Own event listeners
- No shared mutable state
- No external dependencies

### Observer Pattern Usage

Two `IntersectionObserver` instances handle different concerns:

```
Observer 1: Scroll Reveal              Observer 2: Counters
┌──────────────────────┐              ┌──────────────────────┐
│ Targets: .reveal     │              │ Targets: [data-target]│
│ Threshold: 0.15      │              │ Threshold: 0.5        │
│ Root margin: -40px   │              │ Root margin: 0        │
│ Action: add .visible │              │ Action: animate count │
│ One-shot: yes        │              │ One-shot: yes         │
└──────────────────────┘              └──────────────────────┘
```

### Event Listener Strategy

| Event | Handler | Optimization |
|-------|---------|-------------|
| `scroll` (navbar) | `requestAnimationFrame` throttle | Prevents layout thrashing |
| `scroll` (progress) | Passive listener | `{ passive: true }` — no `preventDefault()` overhead |
| `scroll` (back-to-top) | Passive listener | Simple class toggle |
| `click` (menu) | Direct binding | Single handler with toggle logic |
| `click` (anchors) | Delegated per-element | `scrollIntoView({ behavior: 'smooth' })` |

---

## 8. Deployment Architecture

### Production (GitHub Pages)

```
┌─────────────┐      ┌──────────────┐      ┌───────────────┐
│  Developer   │      │   GitHub     │      │   End User    │
│              │      │              │      │               │
│  git push    │─────►│  Lanze09/    │      │  Browser      │
│  main        │      │  Lanze09.    │◄─────│  GET /        │
│              │      │  github.io   │      │               │
└─────────────┘      │              │      └───────────────┘
                      │  ┌────────┐ │
                      │  │ Pages  │ │
                      │  │ Build  │ │
                      │  │ (~30s) │ │
                      │  └────────┘ │
                      │      │      │
                      │  ┌───▼────┐ │
                      │  │ Fastly │ │    ← GitHub's CDN
                      │  │  CDN   │ │    ← Global edge locations
                      │  │ HTTPS  │ │    ← Auto SSL cert
                      │  └────────┘ │
                      └──────────────┘
```

**Properties:**
- Free hosting, no server to manage
- Automatic HTTPS with GitHub-managed certificate
- CDN-backed for global performance
- Deploys on every push to `main`
- No build step (pure static files)

### Development (Flask + Cloudflare Tunnel)

```
┌───────────────────────────────────────────────────┐
│                  Dev Machine                       │
│                                                    │
│  ┌────────────┐       ┌──────────────────────┐   │
│  │  Flask      │◄──────│  cloudflared tunnel  │   │
│  │  :5000      │       │  (quick tunnel)      │   │
│  └────────────┘       └──────────┬───────────┘   │
│                                   │               │
└───────────────────────────────────┼───────────────┘
                                    │
                         ┌──────────▼───────────┐
                         │  Cloudflare Network   │
                         │  *.trycloudflare.com  │
                         └──────────┬───────────┘
                                    │
                         ┌──────────▼───────────┐
                         │  External Browser     │
                         │  (any device)         │
                         └──────────────────────┘
```

### Alternative: PaaS Deployment

```
┌───────────────────────────┐
│  Heroku / Render / Railway │
│                            │
│  Procfile → gunicorn       │
│  requirements.txt → pip    │
│  app.py → WSGI app         │
│                            │
│  Auto-detects Python       │
│  buildpack                 │
└───────────────────────────┘
```

---

## 9. Design Decisions & Rationale

### Why No JavaScript Framework?

| Factor | Framework (React/Next.js) | Vanilla JS (chosen) |
|--------|--------------------------|---------------------|
| Bundle size | 40–150 KB min | 7 KB total |
| Build step | Required (webpack/vite) | None |
| Load time | 1–3s (hydration) | <500ms |
| Hosting complexity | Needs Node.js or SSG | Any static host |
| Maintenance | Dependency updates | Zero dependencies |
| SEO | Requires SSR/SSG config | Native (pure HTML) |

**Decision:** For a single-page portfolio with no dynamic data, vanilla JS provides better performance and simpler deployment with zero trade-offs in functionality.

### Why Flask for Development?

Flask provides Jinja2 templating with `url_for()` for asset paths, making local development cleaner than opening raw HTML files (which would have CORS issues with relative paths). The production build strips Jinja2 syntax back to plain HTML.

### Why "Midnight Gold" Theme?

The design was intentionally differentiated from the reference site (billie.codenext.sbs), which uses a neon cyan/purple cyberpunk aesthetic. "Midnight Gold" uses warm gold (#c9a84c) and copper (#c97b4b) accents on a deep navy background — this conveys professionalism and elegance rather than a "hackathon" vibe, which is more appropriate for enterprise-facing freelance work.

### Why Harvard Resume Format?

- **ATS compatibility:** Single-column, no tables/graphics, standard fonts = 100% parseable by Applicant Tracking Systems
- **AI readability:** Clean heading hierarchy and keyword-rich skill sections optimize for AI resume screening tools
- **Industry acceptance:** Harvard format is the most widely accepted format at Fortune 500 companies and major tech firms
- **Simplicity:** Content-focused, no design clutter

### Why GitHub Pages over Vercel/Netlify?

| Factor | GitHub Pages | Vercel/Netlify |
|--------|-------------|----------------|
| Account needed | Already had GitHub | New account required |
| Custom domain | `username.github.io` | Random subdomain (free tier) |
| Deployment | `git push` | CLI or git integration |
| Build step | None (static files) | Optional |
| CDN | Fastly | Cloudflare/AWS |
| Cost | Free | Free tier available |

**Decision:** GitHub Pages was the natural choice — the user already had a GitHub account, the naming convention (`lanze09.github.io`) is clean and professional, and deployment is a single `git push`.

### Why Inline SVGs Instead of Icon Library?

- Only ~12 unique icons needed
- Inline SVGs add 0 HTTP requests
- Full styling control via CSS (`currentColor`, `stroke`, `fill`)
- No Font Awesome (78 KB) or Lucide (tree-shakeable but needs build step)
- Total SVG markup: ~3 KB across all icons

---

## 10. Performance Considerations

### Asset Budget

| Asset | Size | Gzipped (est.) |
|-------|------|-----------------|
| index.html | 37.4 KB | ~8 KB |
| style.css | 28.8 KB | ~5 KB |
| script.js | 7.3 KB | ~2.5 KB |
| **Total (own assets)** | **73.5 KB** | **~15.5 KB** |
| Google Fonts (2 families) | ~60 KB | ~25 KB |
| **Grand total** | **~133 KB** | **~40 KB** |

This is well under performance budgets. For comparison, a typical React portfolio would be 300–800 KB.

### Optimization Techniques

1. **Font loading:** `<link rel="preconnect">` to Google Fonts reduces DNS/TLS overhead
2. **CSS `will-change`:** Implicit via `transform` and `opacity` animations (GPU-composited)
3. **Passive event listeners:** Scroll handlers marked `{ passive: true }` for smooth scrolling
4. **`requestAnimationFrame` throttle:** Navbar scroll handler avoids layout thrashing
5. **One-shot observers:** `IntersectionObserver.unobserve()` after first trigger prevents re-processing
6. **No layout shifts:** All animated elements use `transform` and `opacity` only (no width/height/margin)
7. **Deferred JS:** Script tag at end of `<body>` — doesn't block rendering
8. **`font-display: swap`:** Google Fonts loaded with `&display=swap` — text visible immediately with fallback

### Lighthouse Expectations

| Metric | Expected Score |
|--------|---------------|
| Performance | 95–100 |
| Accessibility | 90–95 |
| Best Practices | 95–100 |
| SEO | 95–100 |

---

## 11. Security Considerations

| Concern | Status | Notes |
|---------|--------|-------|
| HTTPS | Enforced | GitHub Pages auto-provisions SSL |
| XSS | Mitigated | No dynamic content injection; all content is static |
| CSRF | N/A | No server-side form processing |
| Content Security | Basic | No CSP headers (GitHub Pages limitation) |
| Email exposure | Visible | Email is in HTML source — standard for portfolios |
| PAT security | Cleaned | GitHub token removed from git remote after deployment |
| Dependencies | Zero | No npm/pip runtime deps in production |

### Contact Form Security Note

The form is currently client-side only. When integrating a backend (Formspree, EmailJS), ensure:
- Rate limiting is enabled on the form endpoint
- Honeypot or reCAPTCHA spam protection is added
- Email addresses are not exposed in client-side API keys

---

## 12. Future Enhancements

### Short-term

- [ ] Integrate Formspree/EmailJS for working contact form
- [ ] Add LinkedIn URL to contact section and hero
- [ ] Add a downloadable resume PDF link
- [ ] Add Open Graph image for social media sharing
- [ ] Add Google Analytics or Plausible for visitor tracking

### Medium-term

- [ ] Blog section (could use GitHub-based CMS like Jekyll or Hugo)
- [ ] Dark/light theme toggle
- [ ] Project detail pages with screenshots
- [ ] Testimonials / recommendations section
- [ ] Custom domain (e.g., lanzeavellanoza.dev)

### Long-term

- [ ] CMS integration for content updates without code changes
- [ ] Internationalization (Filipino + English)
- [ ] AI chatbot integration for visitor Q&A about your experience
- [ ] Automated resume generation from portfolio content
