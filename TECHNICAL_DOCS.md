# Technical Documentation

> Lanze Avellanoza — Portfolio & Resume Platform  
> Last updated: 2026-04-15

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Repository Structure](#2-repository-structure)
3. [CV Builder Module](#3-cv-builder-module)
4. [Portfolio Website](#4-portfolio-website)
5. [Frontend Deep Dive](#5-frontend-deep-dive)
6. [Backend & Server](#6-backend--server)
7. [Deployment](#7-deployment)
8. [Development Workflow](#8-development-workflow)
9. [Configuration Reference](#9-configuration-reference)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. Project Overview

This project is a personal branding platform consisting of two modules:

| Module | Purpose | Output |
|--------|---------|--------|
| **CV Builder** | Programmatically generates an ATS-friendly, Harvard-format resume | `.docx` file |
| **Portfolio Website** | Modern single-page portfolio deployed to GitHub Pages | Live website |

**Live site:** https://lanze09.github.io  
**Repository:** https://github.com/Lanze09/Lanze09.github.io

---

## 2. Repository Structure

```
Resume/
├── cv-builder/                          # Resume generator module
│   ├── build_resume.py                  # Python script that builds the .docx
│   ├── Lanze_Avellanoza_Resume.docx     # Generated output resume
│   ├── Lanze Resume.docx               # Original resume (source data)
│   └── ATCP Oracle...pptx              # Accenture CV deck (source data)
│
├── portfolio/                           # Portfolio website module
│   ├── app.py                           # Flask application server
│   ├── requirements.txt                 # Python dependencies (pinned)
│   ├── Procfile                         # Gunicorn process declaration
│   ├── venv/                            # Python virtual environment
│   │
│   ├── templates/
│   │   └── index.html                   # Jinja2 template (Flask version)
│   │
│   ├── static/
│   │   ├── css/style.css                # All styles (Flask version)
│   │   └── js/script.js                 # All interactions (Flask version)
│   │
│   └── dist/                            # Static build (GitHub Pages deploy)
│       ├── index.html                   # Pure HTML (no Jinja2 syntax)
│       ├── css/style.css                # Stylesheet
│       ├── js/script.js                 # JavaScript
│       ├── TECHNICAL_DOCS.md            # This file
│       └── ARCHITECTURE.md              # Architecture guide
```

### Key distinction: `templates/` vs `dist/`

| Directory | Purpose | Template syntax | Deployed to |
|-----------|---------|-----------------|-------------|
| `templates/` + `static/` | Flask development server | `{{ url_for(...) }}` | localhost:5000 |
| `dist/` | Static production build | Plain relative paths | GitHub Pages |

When modifying the site, edit files in `templates/` and `static/`, then re-generate `dist/` (see [Section 8](#8-development-workflow)).

---

## 3. CV Builder Module

### Overview

`build_resume.py` programmatically generates a professional `.docx` resume using the `python-docx` library. It follows the **Harvard resume format** — a clean, single-column, ATS-optimized layout widely accepted by enterprise recruiters and AI resume scanners.

### Dependencies

```
python-docx
python-pptx   # only needed to read the source .pptx
```

### How It Works

1. **Creates a new Word document** with narrow margins (0.5" top/bottom, 0.7" sides)
2. **Defines helper functions:**
   - `set_font(run, ...)` — applies font name, size, bold, italic, color to a run
   - `add_section_header(doc, text)` — creates an uppercase section title with a bottom border line
   - `add_bullet(doc, text, ...)` — creates a styled bullet point with optional bold prefix
   - `add_experience_header(doc, title, company, dates)` — formats a job entry with right-aligned dates via tab stops
3. **Populates sections** in order: Name & Contact, Professional Summary, Technical Skills, Professional Experience, Education, Certifications, Notable Projects
4. **Saves** to `Lanze_Avellanoza_Resume.docx`

### Design Decisions

- **Font:** Calibri (universally supported, ATS-safe)
- **Section headers:** Uppercase with `w:pBdr` bottom border via OpenXML manipulation
- **Dates:** Right-aligned using tab stops at 6.1" (`WD_ALIGN_PARAGRAPH.RIGHT`)
- **Skills:** Grouped by category with bold labels — optimized for keyword matching by ATS parsers
- **No tables/columns/graphics** — ensures 100% ATS readability

### Running the Builder

```bash
cd cv-builder
pip install python-docx python-pptx
python build_resume.py
# Output: Lanze_Avellanoza_Resume.docx
```

### Source Data

The resume content was extracted from two source files:

| File | Content |
|------|---------|
| `Lanze Resume.docx` | Original personal resume with work history, education, skills |
| `ATCP Oracle...pptx` | Accenture internal CV deck with current role details, certifications, tools |

Content was merged, de-duplicated, and tailored for an **AI Software Engineering freelance** target role.

---

## 4. Portfolio Website

### Tech Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Markup | HTML5 (semantic) | SEO-friendly, accessible, zero build step |
| Styling | CSS3 (custom properties, Grid, Flexbox) | No framework overhead, full design control |
| Interactions | Vanilla JavaScript (ES6+) | Lightweight, no React/Vue/Angular bundle size |
| Fonts | Google Fonts (Space Grotesk + Inter) | Modern, professional typography |
| Icons | Inline SVGs | No external icon library dependency |
| Server | Flask 3.1.3 (dev) | Simple Python server for local development |
| Production | Gunicorn (WSGI) | Production-grade server via Procfile |
| Hosting | GitHub Pages | Free, HTTPS, CDN-backed, permanent |

### Design System: "Midnight Gold"

The portfolio uses an original design language called **"Midnight Gold"** — a warm, elegant dark theme.

#### Color Palette

| Token | Value | Usage |
|-------|-------|-------|
| `--bg` | `#080a12` | Primary background (deep navy) |
| `--bg-alt` | `#0c0e18` | Alternating section background |
| `--bg-card` | `#12141e` | Card surfaces |
| `--accent` | `#c9a84c` | Primary accent (warm gold) |
| `--accent-light` | `#dfc06e` | Hover state gold |
| `--copper` | `#c97b4b` | Secondary accent (warm copper) |
| `--text` | `#e4e4e8` | Primary text |
| `--text-sec` | `#8b93a5` | Secondary text |
| `--text-muted` | `#555d6e` | Muted text |
| `--border` | `rgba(255,255,255,.06)` | Subtle borders |
| `--border-accent` | `rgba(201,168,76,.22)` | Gold-tinted borders |

#### Typography

| Element | Font | Weight | Size |
|---------|------|--------|------|
| Headings | Space Grotesk | 600–700 | clamp(2rem, 4vw, 2.6rem) |
| Hero name | Space Grotesk | 700 | clamp(2.8rem, 7vw, 4.8rem) |
| Body text | Inter | 400–500 | 16px base |
| Labels | Space Grotesk | 600 | 0.78rem, uppercase, tracked |
| Tags/badges | Inter | 500 | 0.72–0.78rem |

#### Spacing & Layout

- **Container:** `max-width: 1080px`, centered, `padding: 0 1.5rem`
- **Section padding:** `7rem 0` (desktop), `5rem 0` (mobile)
- **Border radius:** 12px (cards), 8px (inputs), 6px (tags)
- **Transition easing:** `cubic-bezier(.4, 0, .2, 1)` (Material Design standard)

---

## 5. Frontend Deep Dive

### HTML Sections (index.html)

| Section | ID | Description |
|---------|----|-------------|
| Scroll progress | `#scrollProgress` | Fixed top bar showing page scroll percentage |
| Navigation | `#navbar` | Fixed navbar with logo, links, CTA, hamburger |
| Mobile menu | `#mobileMenu` | Slide-in overlay menu for mobile |
| Hero | `#hero` | Full-viewport intro with typing effect |
| About | `#about` | Bio, avatar, stat counters |
| Skills | `#skills` | 5 categorized skill cards |
| Experience | `#experience` | Vertical timeline, 4 roles |
| Projects | `#projects` | 4 project cards (2 enterprise, 2 personal) |
| Certifications | `#certifications` | 4 certification cards |
| Contact | `#contact` | Contact info + form |
| Footer | `.footer` | Copyright + back-to-top link |

### CSS Architecture (style.css)

The stylesheet is organized into 21 numbered sections:

```
1.  CSS Custom Properties          11. Experience / Timeline
2.  Reset & Base                   12. Projects
3.  Layout (container, section)    13. Certifications
4.  Scroll Progress                14. Contact
5.  Navbar                         15. Footer
6.  Mobile Menu                    16. Back to Top
7.  Hero                           17. Reveal Animations
8.  Buttons                        18. Keyframes
9.  About                          19. Responsive: Tablet (≤900px)
10. Skills                         20. Responsive: Mobile (≤768px)
                                   21. Reduced Motion
```

#### Key CSS Techniques

- **CSS Custom Properties** for theming — change `--accent` to retheme the entire site
- **`clamp()`** for fluid typography that scales between mobile and desktop
- **CSS Grid** for layouts (about, skills, projects, stats, certifications, contact)
- **Flexbox** for navigation, buttons, tags, inline elements
- **`backdrop-filter: blur()`** for frosted-glass navbar on scroll
- **Pseudo-element decorations** (gold gradient lines under section titles, card hover borders)
- **`@media (prefers-reduced-motion: reduce)`** for accessibility

#### Responsive Breakpoints

| Breakpoint | Target | Changes |
|------------|--------|---------|
| `≤ 900px` | Tablet | About/contact grids collapse to 1-col, timeline stacks |
| `≤ 768px` | Mobile | Nav links hidden, hamburger shown, sections tighter |
| `≤ 480px` | Small mobile | Buttons full-width, stats 2-col |

### JavaScript Modules (script.js)

All interactions are initialized on `DOMContentLoaded`. The file contains 7 self-contained modules:

#### `initNavigation()`
- Adds `.scrolled` class to navbar when `scrollY > 50` (triggers backdrop blur)
- Tracks active section via scroll position and highlights corresponding nav link
- Toggles mobile menu (slide-in + overlay + body scroll lock)
- Handles smooth scrolling for all `a[href^="#"]` links
- Uses `requestAnimationFrame` for scroll handler throttling

#### `initTypingEffect()`
- Cycles through 5 role phrases in the hero subtitle
- Typewriter effect: types forward at 60–100ms per character, deletes at 30ms
- 2-second pause between phrases, 400ms pause before next phrase
- Targets `#typingText` element

#### `initScrollReveal()`
- Uses `IntersectionObserver` (threshold: 0.15, rootMargin: -40px bottom)
- Elements with `.reveal` class start at `opacity: 0; translateY(28px)`
- When intersecting, adds `.visible` class which transitions to full opacity
- Supports `data-delay` attribute for staggered reveals (used in hero)
- One-shot: `unobserve()` after first trigger

#### `initCounters()`
- Targets all `[data-target]` elements (stat numbers)
- Uses `IntersectionObserver` (threshold: 0.5)
- Animates from 0 to target value over 1500ms
- Easing: cubic ease-out (`1 - (1 - t)^3`)
- Uses `requestAnimationFrame` for smooth 60fps animation

#### `initScrollProgress()`
- Calculates scroll percentage: `scrollY / (scrollHeight - innerHeight)`
- Updates `#scrollProgress` width in real-time
- Passive scroll listener for performance

#### `initBackToTop()`
- Shows `.back-to-top` button when `scrollY > 600`
- Smooth scrolls to top on click

#### `initContactForm()`
- Prevents default form submission
- Shows "Sent!" confirmation for 2.5 seconds
- Resets form after confirmation
- Note: currently client-side only — integrate with Formspree/EmailJS for actual delivery

### Animation Inventory

| Animation | Trigger | Duration | Technique |
|-----------|---------|----------|-----------|
| Hero text stagger | Page load | 0–500ms delays | CSS transition + JS delay |
| Typing effect | Page load | Continuous loop | JS setTimeout chain |
| Scroll reveal | Scroll into view | 700ms | IntersectionObserver + CSS transition |
| Counter animation | Scroll into view | 1500ms | rAF + ease-out cubic |
| Navbar blur | Scroll > 50px | 350ms | CSS transition |
| Card hover lift | Mouse hover | 350ms | CSS `transform: translateY(-4px)` |
| Card gold border | Mouse hover | 350ms/500ms | CSS pseudo-element height |
| Cursor blink | Continuous | 1s | CSS `@keyframes` step-end |
| Scroll cue line | Continuous | 2s | CSS `@keyframes` scaleY |
| Background glows | Continuous | 10–12s | CSS `@keyframes` float |
| Avatar ring spin | Continuous | 30s | CSS `@keyframes` rotate |
| Progress bar | Scroll | Real-time | JS scroll listener |

---

## 6. Backend & Server

### Flask Application (`app.py`)

Minimal Flask server with a single route:

```python
from flask import Flask, render_template

app = Flask(__name__)

@app.route("/")
def index():
    return render_template("index.html")
```

- Serves the Jinja2 template from `templates/index.html`
- Static files auto-served from `static/` by Flask
- Development: `python app.py` → http://localhost:5000
- Production: `gunicorn app:app --bind 0.0.0.0:$PORT` (via Procfile)

### Dependencies (`requirements.txt`)

| Package | Version | Purpose |
|---------|---------|---------|
| Flask | 3.1.3 | Web framework |
| gunicorn | 25.3.0 | Production WSGI server |
| Jinja2 | 3.1.6 | Template engine (Flask dependency) |
| Werkzeug | 3.1.8 | WSGI utility library |
| pyngrok | 8.0.0 | Ngrok tunnel integration |
| click | 8.3.2 | CLI toolkit (Flask dependency) |
| itsdangerous | 2.2.0 | Cryptographic signing |
| MarkupSafe | 3.0.3 | Safe string escaping |
| blinker | 1.9.0 | Signal/event dispatching |
| packaging | 26.1 | Version utilities |
| PyYAML | 6.0.3 | YAML parser (pyngrok dependency) |

---

## 7. Deployment

### Current: GitHub Pages (Production)

**URL:** https://lanze09.github.io  
**Repo:** https://github.com/Lanze09/Lanze09.github.io  
**Source:** `dist/` folder pushed to `main` branch

GitHub Pages automatically serves `index.html` from the repository root. HTTPS is enforced.

#### How it was deployed

```bash
cd portfolio/dist
git init
git add -A
git commit -m "Deploy portfolio site"
git branch -M main
git remote add origin https://github.com/Lanze09/Lanze09.github.io.git
git push -u origin main
```

GitHub auto-detected the `.github.io` naming convention and enabled Pages.

### Alternative: Flask + Cloudflare Tunnel (Development/Preview)

For local development or temporary sharing:

```bash
cd portfolio
source venv/bin/activate
python app.py                    # starts on localhost:5000
cloudflared tunnel --url http://localhost:5000   # public URL
```

### Alternative: Heroku / Render / Railway

The `Procfile` enables one-click deployment:

```
web: gunicorn app:app --bind 0.0.0.0:$PORT
```

Push the `portfolio/` directory to any Heroku-compatible platform.

---

## 8. Development Workflow

### Making Changes

1. **Edit source files** in `portfolio/templates/` and `portfolio/static/`
2. **Test locally** with Flask:
   ```bash
   cd portfolio
   source venv/bin/activate
   python app.py
   # Visit http://localhost:5000
   ```
3. **Regenerate static build:**
   ```bash
   cd portfolio
   sed "s|{{ url_for('static', filename='css/style.css') }}|css/style.css|g; \
        s|{{ url_for('static', filename='js/script.js') }}|js/script.js|g" \
     templates/index.html > dist/index.html
   cp static/css/style.css dist/css/style.css
   cp static/js/script.js dist/js/script.js
   ```
4. **Deploy:**
   ```bash
   cd dist
   git add -A
   git commit -m "Update portfolio"
   git push origin main
   ```
   GitHub Pages rebuilds automatically in ~30 seconds.

### Updating Resume Content

To change the resume `.docx`:

```bash
cd cv-builder
# Edit build_resume.py (modify text, add sections, etc.)
pip install python-docx
python build_resume.py
# Output: Lanze_Avellanoza_Resume.docx
```

---

## 9. Configuration Reference

### CSS Theming

To change the site's color scheme, modify the CSS custom properties in `:root`:

```css
:root {
    --accent:       #c9a84c;   /* Change this for a new primary color */
    --accent-light: #dfc06e;   /* Lighter variant for hovers */
    --copper:       #c97b4b;   /* Secondary gradient color */
    --accent-dim:   rgba(201,168,76,.12);  /* Translucent for backgrounds */
    --accent-glow:  rgba(201,168,76,.25);  /* Glow shadows */
    --border-accent:rgba(201,168,76,.22);  /* Accent borders */
}
```

### Typing Effect Phrases

Edit the `phrases` array in `script.js`:

```javascript
const phrases = [
    'Software Engineer',
    'AI Developer',
    'Full-Stack Developer',
    'Problem Solver',
    'GenAI Specialist'
];
```

### Contact Form

The form currently has a client-side-only handler. To enable real email delivery:

1. Create a free account at [Formspree](https://formspree.io)
2. Replace the form `action` attribute:
   ```html
   <form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
3. Remove the `e.preventDefault()` in `initContactForm()` or delete the function entirely

---

## 10. Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Site shows 404 | GitHub Pages not built yet | Wait 1-2 minutes after push, check repo Settings > Pages |
| CSS not loading | Wrong path in HTML | Ensure `dist/index.html` uses `css/style.css` (relative), not `{{ url_for(...) }}` |
| Fonts not loading | Google Fonts CDN blocked | Check network; fonts gracefully fallback to system sans-serif |
| Typing effect not starting | JS error | Check browser console; ensure `#typingText` element exists |
| Counters stuck at 0 | Not scrolled into view | Counters animate when ≥50% visible in viewport |
| Form not sending emails | No backend configured | Integrate Formspree or EmailJS (see Section 9) |
| Local server won't start | Venv not activated | Run `source venv/bin/activate` first |
| `ModuleNotFoundError: flask` | Dependencies not installed | Run `pip install -r requirements.txt` |
