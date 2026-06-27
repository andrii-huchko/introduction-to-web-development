# Andrii Huchko — Portfolio Website

A personal portfolio website built for the Coursera **Introduction to Web
Development** capstone project. It is a single-page site written with plain
HTML, CSS, and JavaScript — no frameworks or build step — so it can be hosted
directly on GitHub Pages.

🔗 **Live site:** `https://<your-username>.github.io/<repository-name>/`

## Features

| Rubric item | Where it lives |
| --- | --- |
| HTML structure (semantic header / main / sections / footer) | `index.html` |
| Accessibility (alt text, skip link, ARIA labels, focus styles) | `index.html`, `css/styles.css` |
| CSS styling (custom properties, light/dark theme) | `css/styles.css` |
| JavaScript interactivity | `js/script.js` |
| Responsive layout (mobile-first + media queries) | `css/styles.css` |

### JavaScript interactivity included
- Mobile navigation menu (hamburger toggle, closes on link click / Escape)
- Light / dark theme switch (remembers your choice via `localStorage`)
- Project filtering by category
- Animated stat counters and scroll-reveal animations
- Contact form with live validation
- Back-to-top button

## Project structure

```
.
├── index.html          # Page markup
├── css/
│   └── styles.css      # All styles + responsive breakpoints
├── js/
│   └── script.js       # All interactivity
└── assets/             # SVG avatar, project mock-ups, and skill icons
```

## Run locally

Just open `index.html` in a browser — there is no build step. Or serve it:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages

1. Create a new GitHub repository and push these files.
2. In the repo, go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and `/ (root)` folder, then **Save**.
4. Wait a minute, then visit `https://<your-username>.github.io/<repository-name>/`.

## Customize

Replace the placeholder text in `index.html` (About, project descriptions,
social links) with your own. Swap the SVGs in `assets/` for real screenshots if
you like.
