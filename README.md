# VESPERA - Interior Design Agency Website

A static website for an interior design agency showcasing products, services, and portfolio. Built with HTML5, CSS3, and vanilla JavaScript.

## 📋 Table of Contents

- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Getting Started](#getting-started)
- [File Organization](#file-organization)
- [Pages Description](#pages-description)
- [Design System](#design-system)
- [Browser Support](#browser-support)
- [Development Notes](#development-notes)
- [Author](#author)
- [License](#license)

## 🎯 Project Overview

VESPERA is a modern, responsive website for an interior design agency. The website showcases interior decoration services, product catalogs, and provides contact forms for client inquiries. The site features a clean, elegant design with a focus on showcasing interior design work.

**Tagline:** "Interior elegance with VESPERA" - "Reinventing Your Living Spaces"

## ✨ Features

### Core Features
- **Responsive Design** - Fully responsive layout that works on desktop, tablet, and mobile devices
- **Product Showcase** - Multiple product categories including:
  - Dining Rooms (Salle A Manger)
  - Game Rooms (Salle De Jeux)
  - Sports Rooms (Salle De Sport)
  - Bathrooms (Salle De Bains)
  - Accessories (Vases, Shelves, Tables)
- **User Authentication Pages** - Login and Registration forms (frontend only)
- **Contact Form** - Contact form for client inquiries
- **Portfolio Section** - Developer portfolio page
- **About Section** - Company information and statistics
- **Why Choose Us** - Feature highlights (Support, Experience, Creative, Solutions)

### Technical Features
- Mobile hamburger menu navigation
- Smooth transitions and hover effects
- Grid-based product layouts
- Font Awesome icons integration
- Google Fonts integration
- Cross-browser compatibility

## 📁 Project Structure

```
Vespera/
│
├── README.md                 # Project documentation
│
├── HTML Pages (Root)
│   ├── acceuil.html         # Homepage (main landing page)
│   ├── products.html        # Products catalog page
│   ├── accessories.html    # Accessories page
│   ├── contact.html         # Contact form page
│   ├── login.html           # User login page
│   ├── register.html        # User registration page
│   ├── portfolio.html       # Developer portfolio page
│   └── cv.html              # Resume/CV page
│
├── css/                     # Stylesheets directory
│   ├── style_acceuil.css    # Homepage styles
│   ├── style.product.css    # Products page styles
│   ├── accessories.css      # Accessories page styles
│   ├── style.contact.css    # Contact page styles
│   ├── style.log.css        # Login page styles
│   ├── style.sign.css       # Registration page styles
│   ├── portfolio.css        # Portfolio page styles
│   ├── bootstrap.css        # Bootstrap framework
│   └── style2..css          # Additional styles
│
├── js/                      # JavaScript directory
│   └── script.js           # Main JavaScript (mobile menu functionality)
│
└── images/                  # Images directory
    ├── deco1.jpg - deco6.jpg    # Decoration images
    ├── img1.jpg, img2.jpg        # General images
    ├── close.png                 # Close icon
    ├── menu.png                  # Menu icon
    ├── customer-service.png      # Feature icons
    ├── experience.png
    ├── creative-brain.png
    ├── puzzle.png
    └── [other product images]
```

## 🛠 Technologies Used

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Styling with Flexbox and Grid
- **JavaScript (Vanilla)** - Interactive functionality

### External Libraries
- **Font Awesome 6.1.0** - Icon library
  - CDN: `https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.1.0/css/all.min.css`
- **Google Fonts** - Typography
  - Roboto Condensed (main content)
  - Poppins (portfolio page)
- **Bootstrap CSS** - Used in resume page

## 🚀 Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- A local web server (optional, for development)

### Installation

1. **Clone or download the repository**
   ```bash
   git clone [repository-url]
   cd Vespera
   ```

2. **Open the website**
   - **Option 1:** Simply open `acceuil.html` in your web browser
   - **Option 2:** Use a local server for better development experience:
     ```bash
     # Using Python 3
     python -m http.server 8000
     
     # Using Node.js (http-server)
     npx http-server
     
     # Using PHP
     php -S localhost:8000
     ```
     Then navigate to `http://localhost:8000/acceuil.html`

3. **No build process required** - This is a static website with no dependencies to install

## 📄 Pages Description

### 1. Homepage (`acceuil.html`)
- Hero section with company introduction
- Statistics display (450+ projects, 120+ designers, 160+ ongoing projects)
- About company section
- "Why Choose Us" feature grid
- Decoration list showcase
- Footer with social media links

### 2. Products Page (`products.html`)
- Product categories:
  - Salle A Manger (Dining Room)
  - Salle De Jeux (Game Room)
  - Salle De Sport (Sports Room)
  - Salle De Bains (Bathroom)
- Grid layout with product images
- "Order the deco" buttons for each product

### 3. Accessories Page (`accessories.html`)
- Three accessory categories:
  - Vases Modernes (Modern Vases)
  - Etagères En Bois (Wooden Shelves)
  - Tables (Tables)
- Product grid with images and descriptions

### 4. Contact Page (`contact.html`)
- Contact form with fields:
  - First Name
  - Last Name
  - Email
  - Mobile
  - Message (textarea)
- Form submission (frontend only - no backend)

### 5. Login Page (`login.html`)
- User login form
- Email and password fields
- "Remember me" checkbox
- "Forgot password?" link
- Link to registration page

### 6. Registration Page (`register.html`)
- User registration form
- Name, email, and password fields
- "Remember me" checkbox
- Link to login page

### 7. Portfolio Page (`portfolio.html`)
- Developer portfolio for Mohamed BELKHAIR
- Personal introduction
- Skills and experience showcase
- Social media links

### 8. Resume/CV Page (`cv.html`)
- Detailed resume/CV layout
- Work experience timeline
- Skills and tools section
- Education section
- Awards and languages

## 🎨 Design System

### Color Palette
- **Primary Background:** `rgb(245, 245, 235)` - Beige/Cream
- **Accent Color:** `rgb(235, 209, 138)` - Golden/Orange
- **Secondary Accent:** `rgb(165, 89, 42)` - Brown
- **Text Primary:** `#000` - Black
- **Text Secondary:** `#999` - Gray
- **Footer Background:** `#FAF8F4` - Light Beige

### Typography
- **Logo Font:** Bodoni (serif, italic)
- **Main Font:** Roboto Condensed (sans-serif)
- **Portfolio Font:** Poppins (sans-serif)
- **Font Sizes:**
  - Headings: 60px (desktop), 30px (mobile)
  - Body: 1.2em
  - Buttons: 20px

### Layout
- **Grid System:** CSS Grid for product listings
- **Flexbox:** Used for navigation and content alignment
- **Responsive Breakpoints:**
  - Desktop: > 935px
  - Tablet: 588px - 935px
  - Mobile: < 588px

### Components
- **Navigation Bar:** Fixed header with logo and menu links
- **Mobile Menu:** Full-screen sidebar with hamburger toggle
- **Product Cards:** Grid items with hover effects
- **Buttons:** Rounded corners with orange background
- **Forms:** Input fields with labels and validation

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📝 Development Notes

### Current Status
This is a **static frontend-only website**. The following features are not implemented:
- Backend server
- Database integration
- Form submission handling
- User authentication system
- Shopping cart functionality
- Payment processing

### Code Structure
- **HTML:** Semantic markup with proper structure
- **CSS:** Organized by page with consistent naming
- **JavaScript:** Minimal functionality (mobile menu toggle only)

### File Naming Conventions
- HTML files: lowercase with descriptive names
- CSS files: `style.[page].css` format
- Images: descriptive names (deco1.jpg, acc1.jpg, etc.)

### Responsive Design
- Mobile-first approach with media queries
- Breakpoints at 935px and 588px
- Hamburger menu for mobile navigation
- Flexible grid layouts

## 🔧 Future Enhancements (Not Implemented)

If you plan to extend this project, consider:
1. Backend integration (Node.js, PHP, or Python)
2. Database for products and user management
3. Shopping cart and checkout system
4. User authentication with sessions
5. Form submission handling
6. Image optimization and lazy loading
7. SEO optimization
8. Content Management System (CMS)
9. Payment gateway integration
10. Email notification system

## 👤 Author

**Mohamed BELKHAIR**
- Developer: MED.BELKHAIR
- Copyright: © 2023 BELKHAIR Dev104

## 📄 License

This project is a static website template. All rights reserved.

---

## 📞 Support

For questions or support, please use the contact form on the website or reach out through the provided contact information.

**Note:** This is a static website. Forms are for display purposes only and do not currently submit data to a server.

