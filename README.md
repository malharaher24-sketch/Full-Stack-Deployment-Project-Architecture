# AURA — E-Commerce Product Catalog

> A production-ready, full-stack capstone project demonstrating professional-grade web development: modular frontend architecture, client-side routing, optimized assets, and one-command deployment.

![AURA Catalog](https://img.shields.io/badge/status-live-brightgreen) ![HTML](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Vercel](https://img.shields.io/badge/Deploy-Vercel-black?logo=vercel)

---

## Live Demo

🔗 **[aura-catalog.vercel.app](https://aura-catalog.vercel.app)** ← replace with your live URL after deployment

---

## Overview

AURA is a curated e-commerce product catalog built as a Web Development Capstone Project. It demonstrates the full spectrum of modern frontend engineering — from pixel-precise design systems and hand-rolled SPA routing, to cart state management and production deployment — all without a JavaScript framework, keeping the bundle lean and the architecture transparent.

The catalog features 12 products across 6 categories, a working cart with tax and shipping calculations, product detail pages, live search and filtering, and a toast notification system.

---

## Features

| Feature | Details |
|---|---|
| **SPA Router** | Five-page client-side navigation — Home, Catalog, Detail, Cart, About |
| **Product Catalog** | 12 products, 6 categories, real-time search + sort + filter |
| **Product Detail** | Specs table, quantity picker, persistent cart state |
| **Shopping Cart** | Add / remove items, subtotal, 8% tax, free shipping over $100 |
| **Toast Notifications** | Optimistic UI feedback on every cart action |
| **Responsive Layout** | CSS Grid `auto-fill` — works from 320px to 4K |
| **Design System** | CSS custom properties token system with full dark-mode readiness |
| **Zero Dependencies** | No frameworks, no npm install — one HTML file |

---

## Project Structure

```
aura-catalog/
├── index.html          # Single-file SPA — router, components, state, styles
├── README.md           # You are here
└── assets/             # (optional) extracted CSS / JS for multi-file builds
    ├── style.css
    └── main.js
```

For a production Vite build, the recommended structure is:

```
src/
├── components/
│   ├── Nav.js
│   ├── ProductCard.js
│   ├── ProductDetail.js
│   ├── Cart.js
│   └── Toast.js
├── data/
│   └── products.js
├── router.js
├── state.js
└── main.js
```

---

## Architecture

### Client-Side Router

A hand-rolled SPA router manages page transitions without any library:

```js
function navigate(page, navEl) {
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + page).classList.add('active');
  // update nav state, trigger page-specific render, scroll to top
}
```

Pages are CSS-hidden `<div>` elements activated on demand — no network requests, no page reloads.

### State Management

A single `cart` object acts as the source of truth. Every UI component (badge count, cart page, card buttons) reads from it and re-renders on mutation:

```js
let cart = {};  // { productId: quantity }

function addToCart(e, id, qty = 1) {
  cart[id] = (cart[id] || 0) + qty;
  updateCartCount();   // updates nav badge
  filterProducts();    // updates card button state
  showToast(...);      // notifies user
}
```

### Design System

All visual tokens are CSS custom properties, making theming and dark-mode extension trivial:

```css
:root {
  --ink: #0f0f0f;
  --paper: #fafaf8;
  --surface: #f2f1ee;
  --gold: #b8860b;
  --font-head: 'Syne', sans-serif;
  --font-body: 'Inter', sans-serif;
  --radius: 10px;
  --trans: .18s ease;
}
```

### Performance Optimisations

- **Zero JS framework** — no React, Vue, or Angular; the entire interactive app is ~200 lines of vanilla JS
- **Google Fonts via `preconnect`** — eliminates flash of unstyled text
- **CSS `auto-fill` grid** — responsive layout with zero media query breakpoints
- **`backdrop-filter` scoped** — applied only to the sticky nav, not the whole page
- **Inline critical CSS** — no render-blocking external stylesheets
- **Event delegation** — cart and filter events use `onclick` attributes scoped to minimal DOM nodes

---

## Getting Started

### Run locally

No build step required — just open the file:

```bash
git clone https://github.com/your-username/aura-catalog.git
cd aura-catalog
open index.html        # macOS
# or: start index.html  (Windows)
# or: xdg-open index.html (Linux)
```

For a local dev server (recommended for consistent behaviour):

```bash
npx serve .
# → http://localhost:3000
```

---

## Deployment

### Vercel (recommended)

```bash
# Install Vercel CLI once
npm install -g vercel

# From the project root
vercel --prod
```

Vercel auto-detects a static site and deploys in ~10 seconds. Your live URL appears in the terminal.

### Netlify

1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag the project folder onto the page
3. Done — your site is live at a `*.netlify.app` URL

Or via CLI:

```bash
npm install -g netlify-cli
netlify deploy --prod --dir .
```

### GitHub Pages

1. Push to GitHub
2. Go to **Settings → Pages**
3. Set source to `main` branch, `/ (root)`
4. Your site is live at `https://your-username.github.io/aura-catalog`

---

## Extending the Project

This project is designed as a learning scaffold. Here are natural next steps:

### Add a real backend
Connect to [Supabase](https://supabase.com) for a real product database and user auth:

```js
import { createClient } from '@supabase/supabase-js'
const supabase = createClient(SUPABASE_URL, SUPABASE_ANON_KEY)
const { data: products } = await supabase.from('products').select('*')
```

### Migrate to Vite + React

```bash
npm create vite@latest aura-catalog -- --template react
cd aura-catalog && npm install
```

Each component in the current codebase maps directly to a React component.

### Add a payment flow

Integrate [Stripe](https://stripe.com/docs/payments) Checkout by replacing the `checkout()` function with a call to a Stripe Checkout Session endpoint.

---

## Key Concepts Demonstrated

- **Modular component architecture** — each render function is independent and composable
- **Client-side routing** — SPA navigation without a router library
- **Optimistic UI** — cart state updates instantly before any server confirmation
- **CSS custom properties** — a token-based design system that scales
- **Responsive design** — CSS Grid `auto-fill` with `minmax()` for fluid layouts
- **Asset optimisation** — emoji-based product visuals eliminate all image HTTP requests
- **Production deployment** — Vercel / Netlify / GitHub Pages, all supported




## License

MIT — use freely for learning, portfolio, or commercial projects.

---

## Author

Built as a Full-Stack Web Development Capstone Project.  
Designed and developed by **[Your Name]** · [your-portfolio.com](https://your-portfolio.com) · [LinkedIn](https://linkedin.com)

---

*AURA — Crafted for the discerning everyday.*
