# VESPERA

Static website for a fictional interior design agency, built with HTML, CSS and vanilla JavaScript.
The site presents the agency, its room designs and accessories, plus contact, login and sign-up pages.

> Interior elegance with VESPERA — Reinventing your living spaces.

## Pages

| Page | File | Content |
|:---|:---|:---|
| Home | `acceuil.html` | Introduction, key figures, about section, "Why choose us", decoration showcase |
| Products | `products.html` | Dining rooms, game rooms, sports rooms and bathrooms, each with an order button |
| Accessories | `accessories.html` | Modern vases, wooden shelves and tables |
| Contact | `contact.html` | Form: first name, last name, email, phone, message |
| Login | `login.html` | Email and password, "remember me", link to sign-up |
| Sign-up | `register.html` | Name, email and password, link to login |
| Portfolio | `portfolio.html` | Developer introduction, skills, social links |
| CV | `cv.html` | Experience, skills, education, awards, languages |

## Features

- Responsive layout for desktop, tablet and mobile (breakpoints at 935px and 588px)
- Hamburger menu on small screens
- Product grids built with CSS Grid, navigation with Flexbox
- Hover effects and transitions on cards and buttons

The site is frontend only: forms do not send data, and login and sign-up are not connected to any backend.

## Tech stack

- HTML5, CSS3, JavaScript
- [Font Awesome 6.1](https://fontawesome.com/) for icons
- Google Fonts: Roboto Condensed (main text), Poppins (portfolio)
- Bootstrap CSS on the CV page

## Project structure

```
Vespera/
├── acceuil.html          Home page
├── products.html
├── accessories.html
├── contact.html
├── login.html
├── register.html
├── portfolio.html
├── cv.html
├── css/                  One stylesheet per page, plus bootstrap.css
├── js/
│   └── script.js         Mobile menu toggle
└── images/               Product, decoration and icon images
```

## Running locally

No installation or build step is needed. Open `acceuil.html` in a browser, or start a local server:

```bash
python -m http.server 8000
```

Then go to http://localhost:8000/acceuil.html.

## Design

| Role | Color |
|:---|:---|
| Background | `rgb(245, 245, 235)` cream |
| Accent | `rgb(235, 209, 138)` gold |
| Secondary accent | `rgb(165, 89, 42)` brown |
| Footer | `#FAF8F4` |
| Text | `#000` and `#999` |

The logo uses Bodoni italic. Headings are 60px on desktop and 30px on mobile.

## Possible improvements

- Backend to handle forms and user accounts
- Database for the product catalog
- Image optimization and lazy loading

## Author

Mohamed BELKHAIR, 2023.
