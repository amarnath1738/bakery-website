<div align="center">

# 🍰 Sweet Crumb Bakery

**A colorful, animated, multipage bakery website — built with pure HTML & CSS.**

[![Live Demo](https://img.shields.io/badge/🌐_Live_Demo-View_Site-ff6f91?style=for-the-badge)](https://amarnath1738.github.io/bakery-website/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](#)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](#)

</div>

---

## ✨ Overview

Sweet Crumb Bakery is a fully responsive, animated multipage website template built for a local bakery. It's designed to be **eye-catching and warm** — floating sprinkle emojis, soft blob backgrounds, scroll-reveal animations, and a pink/gold/brown palette that feels like a fresh batch of pastries.

All bakery details (name, address, hours, prices, testimonials) are left as `[bracketed placeholders]`, ready to be swapped for real content.

## 🔗 Live Demo

**[amarnath1738.github.io/bakery-website](https://amarnath1738.github.io/bakery-website/)**

## 📄 Pages

| Page | File | Description |
|---|---|---|
| 🏠 Home | `index.html` | Hero banner, scrolling marquee, about & menu teasers, call-to-action |
| 📖 About | `about.html` | Bakery story, timeline badge, "Why Choose Us" values |
| 🧁 Menu | `menu.html` | Full menu split into Breads & Pastries / Cakes & Sweets |
| 🖼️ Gallery | `gallery.html` | Photo grid showcasing baked goods |
| 💬 Reviews | `testimonials.html` | Customer testimonial cards |
| 📍 Contact | `contact.html` | Contact info, styled form, map placeholder |

## 🎨 Features

- **Fully responsive** — clean layout across desktop, tablet, and mobile with a collapsible nav menu
- **Scroll-reveal animations** powered by `IntersectionObserver`
- **Floating sprinkle emojis**, pulsing gradient blobs, and a spinning "years of baking" badge
- **Animated marquee ticker** for featured items
- **Hover-interactive menu & gallery cards** with tilt/scale effects
- **Shared header/footer** across all pages with active-page nav highlighting
- No frameworks, no build step — just HTML, CSS, and vanilla JS

## 🛠️ Tech Stack

- **HTML5** — semantic, multipage structure
- **CSS3** — custom properties, gradients, keyframe animations, Grid/Flexbox layout
- **Vanilla JavaScript** — mobile nav toggle, scroll-reveal observer, contact form handling
- **Google Fonts** — [Pacifico](https://fonts.google.com/specimen/Pacifico) + [Poppins](https://fonts.google.com/specimen/Poppins)
- **Unsplash** — placeholder photography

## 📁 Project Structure

```
bakery-website/
├── index.html          # Home
├── about.html           # About
├── menu.html             # Menu
├── gallery.html           # Gallery
├── testimonials.html       # Reviews
├── contact.html             # Contact
├── style.css                # All styles & animations
└── script.js                 # Nav toggle, scroll reveal, form handling
```

## 🚀 Getting Started

No build tools required — just clone and open.

```bash
git clone https://github.com/amarnath1738/bakery-website.git
cd bakery-website
open index.html   # or double-click the file
```

## ✏️ Customizing

1. Search each HTML file for `[bracketed placeholders]` — bakery name, address, phone, hours, year founded, testimonials — and replace with real details.
2. Swap the Unsplash `<img src="...">` URLs for your own bakery photos.
3. Update colors in `style.css` under the `:root` variables (`--pink`, `--gold`, `--brown`, etc.) to match your brand.
4. Hook up `contact.html`'s form to a real email/booking service (currently shows a placeholder confirmation).

## 📜 License

Free to use and modify for your own bakery or personal project.

---

<div align="center">
Made with 🧁 and a little help from Claude Code
</div>
