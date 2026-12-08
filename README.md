# Cookie Crush - Bakery & Café Website

## Project Description
**Cookie Crush** is a multi-page static business website designed for a bakery and café specializing in freshly baked cookies, custom cakes, and handcrafted coffees. Developed as our Information & Communication Technology (ICT) final semester project at FAST-NUCES (Chiniot-Faisalabad Campus), this project demonstrates semantic web structure, responsive layouts, and consistent UI styling using pure HTML5 and CSS3 without JavaScript.

## Website Pages & Features
* **Home (`index.html`):** Welcome hero section, navigation bar, featured best-sellers, combo deals, and store footer.
* **Menu (`menu.html`):** Categorized product cards for Cookies, Cakes, and Coffees, along with a combo pricing table.
* **About Us (`about.html`):** The Cookie Crush brand story, baking philosophy, and team highlights.
* **Contact Us (`contact.html`):** Store location details, opening hours, and a styled customer inquiry/order form.

## Technologies Used
* **HTML5** – Semantic page structure and multi-page navigation.
* **CSS3** – Custom styling, Flexbox/Grid layouts, hover animations, and responsive media queries.

## Project Folder Structure
```text
Cookie-Crush-Cafe/
├── index.html
├── menu.html
├── about.html
├── contact.html
├── css/
│   ├── style.css
│   ├── home.css
│   ├── menu.css
│   ├── pages.css
│   └── responsive.css
├── images/
│   ├── home/         hero-aesthetic.jpg, chunk-cookie.jpg, velvet-cake.jpg, caramel-latte.jpg
│   ├── menu/         lotus-cookie.jpg, oatmeal-raisin.jpg, pistachio-cookie.jpg,
│   │                 berry-cheesecake.jpg, carrot-cake.jpg, fudge-cake.jpg,
│   │                 cappuccino.jpg, cold-brew.jpg, iced-mocha.jpg
│   ├── banners/      menu-banner.jpg, about-banner.jpg, contact-banner.jpg
│   ├── about/        bakery-story.jpg
│   └── logo.png
└── README.md
```

## Responsive Design
The website adapts cleanly across screen sizes via modular media queries in `css/responsive.css`:
* **Desktop (`> 960px`):** Multi-column product grids, 4-column menu layout, and side-by-side About/Contact layouts.
* **Tablet (`≤ 960px`):** 2-column grids for cards and footer sections, with stacked About and Contact layouts.
* **Mobile (`≤ 640px`):** Single-column card stacking, wrapped navigation links, and scaled hero typography.

## How to Run Locally
No build tools or server setup are required since the project uses pure HTML5 and CSS3:
1. Clone the repository:
   ```bash
   git clone https://github.com/abdullahkhalid0053/Cookie-Crush-Cafe.git
   ```
2. Open the `Cookie-Crush-Cafe` folder and double-click `index.html` to launch it in any web browser.
3. Or browse the live deployed version directly: [https://abdullahkhalid0053.github.io/Cookie-Crush-Cafe/](https://abdullahkhalid0053.github.io/Cookie-Crush-Cafe/)

## Group Members
* **Abdullah Khalid** (26F-0053) — Team Leader *(About Us & Contact pages)*
* **Airij Arif** (26F-0036) *(Menu page & party combo pricing table)*
* **Rana Muhammad Hassan** (26F-0016) *(Home page & café layout)*

## Academic Project Information
* **Project:** Cookie Crush — Bakery & Café Website
* **Course:** Applications of Information & Communication Technologies (ICT)
* **Institution:** National University of Computer & Emerging Sciences (FAST-NUCES), Chiniot–Faisalabad Campus
* **Submission Date:** 6 December 2026
* **Live Website:** https://abdullahkhalid0053.github.io/Cookie-Crush-Cafe/
* **Restrictions Met:** HTML5 + CSS3 only, zero JavaScript, four linked pages, modular external stylesheets (`css/`).
