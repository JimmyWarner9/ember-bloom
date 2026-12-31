<div align="center">

# ☕ Ember & Bloom

### Specialty Coffee E-Commerce

*A beautifully crafted specialty coffee shopping experience built with modern web technologies.*

![React](https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer_Motion-11-0055FF?style=flat-square&logo=framer&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=flat-square&logo=vite&logoColor=white)

[Features](#-features) • [Tech Stack](#-tech-stack) • [Getting Started](#-getting-started) • [Project Structure](#-project-structure) • [Screen descriptions](#-screen-descriptions)

</div>

---

> **Repository status** — This checkout contains the project description only. The storefront source, build configuration and screenshots are not included.

## ✨ Features

### 🛍️ Shopping Experience
- **Product Catalog** — Six curated specialty coffees from around the world
- **Smart Search** — Real-time filtering by name, origin, or flavor notes
- **Category Filters** — Browse by roast level (Light, Medium, Dark)
- **Product Details** — Rich detail modals with origin, altitude, process, and tasting notes

### 🛒 Cart & Checkout
- **Slide-out Cart** — Elegant animated cart sidebar
- **Quantity Controls** — Increment, decrement, and remove items
- **Live Totals** — Real-time subtotal, shipping calculation, and order total
- **Free Shipping** — Automatic free shipping threshold ($40+)
- **Simulated Checkout** — Complete checkout flow with order confirmation

### 🎨 Design & UX
- **Warm Visual Style** — Refined coffee-inspired color palette with cream, espresso, and caramel tones
- **Smooth Animations** — Framer Motion transitions throughout
- **Responsive Layout** — Fully adaptive from mobile to desktop
- **Keyboard Shortcuts** — Press `/` to focus search, `Esc` to close modals
- **Toast Notifications** — Visual feedback for cart actions
- **Favorites** — Heart icon to save favorite coffees

---

## 🛠️ Tech Stack

| Category | Technology |
|----------|-----------|
| **Framework** | React 18 |
| **Language** | TypeScript 5 |
| **Build Tool** | Vite 6 |
| **Styling** | Tailwind CSS 4 |
| **Animations** | Framer Motion 11 |
| **Icons** | Lucide React |
| **Routing** | React Router DOM 6 |

---

## 🚀 Getting Started

To read the project overview locally, clone this repository.

```sh
git clone https://github.com/JimmyWarner9/ember-bloom.git
cd ember-bloom
```

Open `README.md` in a Markdown viewer. There is no `package.json` on `main`, so this checkout cannot install or run the storefront. A runnable release would need the application source, dependency manifest, build configuration and referenced assets.

---

## 📁 Project Structure

The following tree describes the intended application layout.

```
ember-bloom/
├── index.html              # Entry HTML with theme setup & fonts
├── package.json            # Dependencies & scripts
├── tsconfig.json           # TypeScript configuration
├── vite.config.js          # Vite build configuration
├── src/
│   ├── main.tsx            # React entry point
│   ├── App.tsx             # Main application component
│   └── index.css           # Global styles & Tailwind theme
└── dist/                   # Production build output
```

---

## 📸 Screen descriptions

### Hero Section
Dark, immersive hero with gradient overlay and call-to-action.

### Product Grid
Responsive card layout with hover animations, flavor note tags, and quick-add buttons.

### Product Detail Modal
Full product information including origin, altitude, processing method, and tasting notes.

### Cart Sidebar
Slide-out cart with quantity controls, order summary, and shipping calculation.

### Checkout Flow
Multi-step checkout with order summary, shipping form, and simulated payment.

---

## ☕ The Coffee Collection

| # | Coffee | Origin | Roast | Price |
|---|--------|--------|-------|-------|
| 1 | Ethiopian Yirgacheffe | Ethiopia | Light | $24.50 |
| 2 | Colombian Supremo | Colombia | Medium | $19.90 |
| 3 | Sumatra Mandheling | Indonesia | Dark | $22.00 |
| 4 | Kenya AA Nyeri | Kenya | Light | $28.00 |
| 5 | Guatemala Antigua | Guatemala | Medium | $21.50 |
| 6 | Brazilian Santos | Brazil | Dark | $17.50 |

---

## 🎨 Design System

### Color Palette

| Name | Hex | Usage |
|------|-----|-------|
| Cream | `#FAF6F1` | Background |
| Espresso | `#2D1B18` | Primary text |
| Mocha | `#6B4226` | Secondary text |
| Caramel | `#C8956C` | Accent / CTA |
| Latte | `#E8D5C4` | Subtle borders |
| Sage | `#7C8C6E` | Success / info |

### Typography

- **Display** — Playfair Display (serif) for headings
- **Body** — Inter (sans-serif) for UI text

---

## ⌨️ Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `/` | Focus search input |
| `Esc` | Close active modal/panel |

---

## 📄 License

This project is open source and available under the MIT License.

---

<div align="center">

**Crafted with ☕ and care**

[Back to top](#-ember--bloom)

</div>
