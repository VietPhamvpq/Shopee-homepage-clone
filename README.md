# 🛒 Viet-Shop — Shopee Homepage UI Clone

A pixel-focused front-end recreation of the **Shopee e-commerce homepage**, built from scratch using pure **HTML5** and **CSS3** with **BEM** naming conventions and a custom 12-column grid layout.

## ✨ Key UI Components & Features

- **Top Navigation Bar:**
  - App download QR code popover (`App Store` & `Google Play`) on hover.
  - Interactive **Notifications dropdown** with scale-growth keyframe animation (`headerNotifyGrowth`) and viewed-state styling.
  - Logged-in user profile dropdown (`Tài khoản của tôi`, `Đơn mua`, `Đăng xuất`).
- **Search Bar & Mini Cart:**
  - Search input with focus-triggered **Search History** dropdown and scope selector (`Trong Shop` / `Ngoài Shop`).
  - **Shopping Cart preview** with item counter badge, scrollable product list, item removal controls, and empty-cart fallback state.
- **Product Discovery & Catalog:**
  - **Category Sidebar** with active indicator states and smooth horizontal hover transitions.
  - **Sort & Filter Bar** (`Phổ biến`, `Mới nhất`, `Bán chạy`, price sorting dropdown, and quick page pagination controls).
  - **5-Column Product Grid (`grid__column-2-4`):** Product cards featuring discount ribbons, "Yêu thích" badges, star ratings, sold counters, origin labels, and subtle elevation on hover.
  - **Pagination & Multi-Column Footer:** Full page navigation bar and 5-column footer with customer care links, categories, social links, and app download QR section.

## 🛠️ Tech Stack & Architecture

- **HTML5:** Semantic structure (`<header>`, `<nav>`, `<footer>`) with FontAwesome, Themify Icons, and Normalize.css.
- **CSS3:**
  - **Architecture:** Separated into `base.css` (CSS variables, Roboto typography, grid system, reusable buttons/pagination) and `main.css` (component-specific styles & animations).
  - **Methodology:** Strict **BEM (Block Element Modifier)** class naming (`header__navbar`, `home-product-item__sale-off`, etc.).
  - **Layout:** Custom Flexbox-based grid system (`1200px` container, 2-column sidebar + 10-column content area, 5-column product grid).

## 📂 Project Structure

```text
shopee/
├── index.html                  # Main homepage markup
└── assets/
    ├── css/
    │   ├── base.css            # Design tokens (:root variables), grid system, shared UI classes
    │   └── main.css            # Header, search, cart, sidebar, product cards, and footer styles
    ├── font/
    │   ├── fontawesome/        # FontAwesome icon assets
    │   ├── themify-icons/      # Themify icon assets
    │   └── Roboto/             # Local variable & italic Roboto font files
    └── img/
        ├── qr.jpg              # App download QR code
        ├── apple.jpg           # App Store badge
        ├── google.jpg          # Google Play badge
        ├── avata_img/          # User profile avatar
        ├── cart_img/           # Empty cart illustration
        └── notify_img/         # Notification thumbnails

```

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/VietPhamvpq/Self-study_Project_HTML.git
   ```
2. Navigate to the project folder and open `shopee/index.html` in any modern web browser (or launch with the **Live Server** extension in VS Code).

## 👨‍💻 Author

**Pham Quoc Viet** — [GitHub](https://github.com/VietPhamvpq) · [vietphamq251206@gmail.com](mailto:vietphamq251206@gmail.com)
