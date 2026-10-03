# Phil's Grills - Web Application Architecture

## Deployed Application URL
[https://storage.googleapis.com/phils-grills-bucket/index.html](https://storage.googleapis.com/phils-grills-bucket/index.html)

## Overview & Architecture
Phil's Grills is a single-page web application (SPA) designed as an e-commerce platform for electric grills, accessories, covers, and replacement parts.

- **Frontend Framework:** React 18 (loaded via CDN with Babel in-browser transpilation)
- **UI & Styling:** Bootstrap 5.3 + Custom CSS overrides
- **Data Architecture:** Asynchronous client-side fetching from `products.json` hosted on Google Cloud Storage
- **Hosting Infrastructure:** Google Cloud Storage static web server

---

## React Component Structure & State Management

1. **`App` (Root Component):**
   - Manages top-level navigation state (`view` state switching between Home, Shop, Product Detail, Cart, Sign In, and Create Account).
   - Manages persistent global shopping cart state (`cart` array) and category filtering logic.
   - Houses global layout structures (Navigation Header and Footer).

2. **`HomeView`:**
   - Displays a styled hero section with call-to-action buttons.
   - Dynamically highlights featured products filtered directly from the product dataset.

3. **`ShopView`:**
   - Renders interactive category filter buttons and product cards with dynamic pricing, ratings, stock indicators, and badges.
   - Implements client-side pagination to chunk catalog listings for optimal display.

4. **`ProductDetailView`:**
   - Renders complete product specifications (SKU, brand, size, voltage, temperature range, power options, and stock quantities).
   - Provides option selectors for color/power preferences and quantity adjustments before adding items to the cart.

5. **`CartView`:**
   - Calculates dynamic order subtotals, tax estimates, and free shipping thresholds.
   - Allows users to modify item quantities or remove items dynamically with real-time UI re-rendering.

6. **`AccountView` & `CreateAccountView`:**
   - Houses stateful authentication and registration forms.
   - Executes field-level client-side validation logic using regular expressions for real-time input feedback.