# LK — Freelance Frontend Developer Portfolio

A luxury dark-themed personal portfolio website built with pure **HTML5**, **CSS3**, and **Vanilla JavaScript**—no frameworks, CSS libraries, or build tools required.

## Design System
- **Primary Background:** `#090909`
- **Secondary Background:** `#111111`
- **Metallic Gold Accent:** `#D4AF37`
- **Typography:** `Playfair Display` (editorial headings) & `Plus Jakarta Sans` (clean UI & body)

## Project Structure

```text
developer-portfolio/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── assets/
│   └── images/
│       ├── hero-abstract.jpg
│       └── ironvault-preview.jpg
└── README.md
```

## Implemented Sections & Features
- **Header & Navigation:** `LK` monogram logo, section links, gold `Let's Talk` CTA, scroll spy, and keyboard-accessible mobile drawer.
- **Hero:** Editorial introduction, availability label (`AVAILABLE FOR FREELANCE PROJECTS`), dual CTAs, and luxury abstract visual.
- **About:** Honest positioning as an emerging freelance frontend developer with four core capability highlights.
- **Skills:** Clearly separates core skills (`Frontend` & `Tools`) from technologies currently being learned (`Learning`) without fabricated percentages.
- **Projects:** Features **IRONVAULT FITNESS** (with live Netlify and GitHub links) plus two clearly labeled future project placeholders.
- **Services:** Business Landing Pages, Responsive Business Websites, Website Redesign, Frontend UI Development, and Website Maintenance.
- **Contact:** Accessible inquiry form clearly marked as a **Demo Mode** preview until a backend endpoint is configured, plus configurable email placeholder and GitHub profile link.
- **Footer:** `LK` logo, tagline, navigation links, GitHub link, and dynamic copyright year.

## Running Locally
Open `index.html` directly in a browser, or serve the folder over a local static HTTP server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Before Deploying Live
1. Replace the placeholder email `your-email@example.com` in `index.html` (`#contact`) with your real email address.
2. Connect the `#contact-form` in `index.html` / `js/script.js` to a real form backend (e.g., Netlify Forms, Formspree, or a custom API endpoint) and remove the demo-mode banner.
3. Replace the Project 2 and Project 3 placeholders in `index.html` as new projects are completed.
