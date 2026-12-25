# Gyan Niketan — School Website Concept

A modern, responsive single-page website concept for **Gyan Niketan, Patna** — a CBSE school. It showcases the school's academics, facilities and campus life with a clean, warm design.

![Gyan Niketan home page](docs/screenshots/home.webp)

## ✨ Sections

- **Sticky glass navbar** — Home, About, Academics, Admissions, Alumni, Contact, More, plus a Student Login button and a mobile menu
- **Hero** — "Gyan Niketan — Excellence in Education" with a "Mandatory Disclosure" CTA and "Explore Our Campus" button
- **Stats counters** — 39+ years of excellence, 4000+ happy students, 130+ expert teachers
- **Vision & Mission** (`#founder-desk`) — the school's guiding philosophy
- **Facilities** (`#facilities`) — Academic Excellence, Science Laboratories, AI and Robotics Lab, Sports Complex, Library, Transportation
- **Contact** (`#contact`) — Visit Us, Call Us, Email Us
- **Footer** — quick links and school info

## 🛠️ Built with

- **HTML5** — single file (`index.html`)
- **Tailwind CSS** (CDN) with a custom theme (primary navy `#0f172a`, secondary amber `#f59e0b`, accent blue `#3b82f6`)
- **`nav.css`** — custom styles, glassmorphism navbar, animations (float, glow, slide, fade, scale, rotate) and responsive rules
- **Vanilla JavaScript** — animated stat counters, mobile menu toggle, sub-navbar behavior
- **Font Awesome 6.4**, **Google Fonts** (Inter + Material Symbols)

## 📁 Project structure

```
GYA/
├── index.html   # The whole site (HTML + Tailwind + JS)
└── nav.css      # Custom styles and animations
```

## 🚀 Run it locally

```bash
xdg-open index.html
# or
python3 -m http.server 8000
```

> Tailwind, Font Awesome and Google Fonts load from CDNs, so an internet connection is needed for full styling.

## 📝 Notes

- This is a front-end concept/demo, not the school's official website.
- The page references `logo.png` for the navbar logo and favicon, but that image isn't in the repo yet — add it to fix the placeholder logo.

## 👤 Author

**Aryan** ([@KanpachiZaraki](https://github.com/KanpachiZaraki))
