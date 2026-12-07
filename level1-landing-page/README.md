# Launchpad - Responsive Landing Page

**Codveda Technology | Front-End Development Internship | Level 1 (Basic) - Task 1**

A modern, fully responsive landing page built with **HTML5, CSS3 and vanilla JavaScript**. No frameworks, no libraries, no build step.

---

## Screenshots

| Hero | Features |
|---|---|
| ![Hero](screenshots/01-hero.png) | ![Features](screenshots/02-features.png) |

| How it works | Pricing |
|---|---|
| ![How it works](screenshots/03-how-it-works.png) | ![Pricing](screenshots/04-pricing.png) |

| Call to action and footer |
|---|
| ![CTA and footer](screenshots/05-cta-footer.png) |

---

## Live Demo

- **Live site:** _add your Netlify / Vercel / GitHub Pages link here_
- **Repository:** _add your GitHub repo link here_

---

## Task Objectives and How They Were Met

| Objective | Implementation |
|---|---|
| Semantic HTML for accessibility and SEO | `header`, `nav`, `main`, `section`, `article`, `footer`, a skip link, ARIA labels, meta description |
| CSS Flexbox or Grid for layout | Flexbox for navbar, buttons and footer; CSS Grid for features, steps and pricing |
| Mobile-first responsiveness with media queries | Base styles target phones; breakpoints at **768px** (tablet) and **1024px** (desktop) |
| Smooth scrolling and basic animations | `scroll-behavior: smooth`, scroll-reveal cards, floating hero graphic, animated counters, hover effects |

## Features

- Sticky navigation bar with an animated hamburger menu on mobile
- Active nav link highlighting while scrolling
- Hero section with call-to-action buttons and animated statistics
- Six feature cards, a three-step "How it works" section and a three-tier pricing section
- Call-to-action banner and footer
- Back-to-top button
- Respects the `prefers-reduced-motion` setting
- Visible keyboard focus styles and Escape key closes the mobile menu

## Tech Stack

- **HTML5** (semantic markup)
- **CSS3** (custom properties, Grid, Flexbox, media queries, keyframes)
- **JavaScript (ES6)** (DOM manipulation, IntersectionObserver, event listeners)

## Project Structure

```
level1-landing-page/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── script.js
├── images/
│   └── favicon.svg
├── screenshots/
│   └── (preview images used in this README)
└── README.md
```

## Getting Started

1. Clone the repository
   ```bash
   git clone <your-repo-url>
   cd level1-landing-page
   ```
2. Open `index.html` in any modern browser, or use the **Live Server** extension in VS Code.

No installation required.

## Responsive Breakpoints

| Device | Width | Layout |
|---|---|---|
| Mobile | below 768px | Single column, hamburger menu |
| Tablet | 768px and above | Two-column feature grid, three-column steps and pricing |
| Desktop | 1024px and above | Full navbar, two-column hero, three-column grids |

## Customisation

All colours, radius and shadows are CSS variables at the top of `css/style.css`:

```css
:root {
  --primary: #4f46e5;
  --accent: #06b6d4;
  --text: #1e293b;
}
```

Change these values to re-theme the entire page.

## Future Improvements

- Advanced GSAP animations (Level 3, Task 3)
- Lighthouse performance optimisation (Level 3, Task 2)

## Author

**Niraj Shinde**
Pune, Maharashtra, India

- LinkedIn: _add your profile link_
- GitHub: _add your profile link_

---

`#CodvedaJourney` `#CodvedaExperience` `#FutureWithCodveda` `#CodvedaProjects` `#CodvedaAchievements`
