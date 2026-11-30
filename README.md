# Dine House — Premium Restaurant Website

A modern, responsive, multi-page restaurant website built with **HTML5**, **CSS3**, and **Vanilla JavaScript (ES6+)** for **Dine House**, located at **Prasandi Market, Block F, Gamma 1, Greater Noida, Uttar Pradesh – 201310, India** (`+91 95404 01524`).

## Project Folder Structure

```text
DineHouse/
├── index.html          # Homepage (Hero, About, Popular Dishes, Categories, Special, Why Us, Testimonials, Gallery, Footer)
├── about.html          # Restaurant Story, Mission, Vision, Culinary Team & Quality Standards
├── menu.html           # Interactive Menu with Category Filter, Search, Diet Filter & Price Sorting
├── food-details.html   # Dynamic Dish Details Page (?id=...) with Quantity Selector & Related Dishes
├── gallery.html        # Filterable Photo Gallery with Full-Screen Interactive Lightbox
├── cart.html           # LocalStorage Shopping Cart with Quantity Controls, GST & Promo Coupons
├── checkout.html       # Delivery Checkout Form, Demo Payment Methods & Unique Order Confirmation
├── reservation.html    # Table Reservation Form with Past-Date Blocking & Instant Reservation ID
├── contact.html        # Contact Form, Opening Hours, Social Links & Embedded Google Map
├── login.html          # Demonstration Guest Login UI with Password Toggle
├── register.html       # Demonstration Guest Registration UI
├── css/
│   ├── style.css       # Design Tokens, Typography, Navbar, Hero, Split Layouts & Footer
│   ├── components.css  # Buttons, Food Cards, Category Cards, Forms, Lightbox & Toast Alerts
│   ├── menu.css        # Menu Filters, Food Details, Cart & Checkout Layouts
│   └── responsive.css  # Desktop, Laptop, Tablet & Mobile Breakpoints
├── js/
│   ├── main.js         # Global Cart State, Navbar Auth Badge, Mobile Drawer, Scroll Reveal & Lightbox
│   ├── menu.js         # 24-Dish Multi-Cuisine Catalog, Popular Dishes & Food Details Renderer
│   ├── cart.js         # Cart Quantity Management, 5% GST Calculation & Promo Coupon System
│   ├── checkout.js     # Checkout Validation, Demo Payment UI & Order Reference Generator
│   ├── reservation.js  # Table Booking Validation & Reservation ID Generator
│   ├── contact.js      # Contact Form Validation
│   └── auth.js         # Demonstration LocalStorage Login/Register & Logout
├── images/
│   ├── logo/           # Custom SVG Brand Logo & Favicon
│   ├── banner/         # Offline SVG Banner Fallback
│   ├── food/           # Offline SVG Dish Fallback
│   ├── restaurant/     # Offline SVG Interior Fallback
│   ├── chefs/          # Offline SVG Chef Fallback
│   └── customers/      # Offline SVG Guest Avatar Fallback
└── README.md
```

## How to Run in VS Code with Live Server

1. Extract `DineHouse.zip` to a folder on your computer.
2. Open **Visual Studio Code**, click **File > Open Folder...**, and select the `DineHouse` folder.
3. Install the **Live Server** extension (`ritwickdey.LiveServer`) from the VS Code Extensions marketplace if not already installed.
4. Right-click `index.html` in the VS Code Explorer and select **Open with Live Server** (or click **Go Live** in the bottom-right status bar).
5. Your default browser will open `http://127.0.0.1:5500/index.html`.

## Sample Promo Codes (Cart Page)

- `DINE10` — 10% off orders ₹299 and above
- `DINE15` — 15% off Today's Special orders ₹499 and above
- `WELCOME100` — ₹100 flat off orders ₹599 and above

## Demonstration Notes

- Sample menu prices (INR), ratings, opening hours, offers, and guest reviews are clearly labeled for demonstration and verification.
- Checkout payment options, table reservations, contact form submissions, and `localStorage` login/registration operate as frontend demonstration workflows.
