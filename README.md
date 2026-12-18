# Aaranya — Premium Indian Spice E-commerce Demo

A polished three-page React + TypeScript storefront with Home, Shop and Checkout routes.

## Run locally
1. Install Node.js 20+.
2. In this folder run `npm install`.
3. Run `npm run dev` and open the Vite URL.
4. Run `npm run build` to create the production bundle in `dist/`.

## Included
- Responsive editorial homepage with hero, collections, story, bestsellers, journal and newsletter UI
- Product catalogue, category filters, search and price sorting
- Add-to-bag interactions, cart drawer, quantity controls and item removal
- Checkout details, Indian PIN/phone validation, delivery choice, coupon demo (`AARANYA10`), UPI/card/net banking/COD selection and mock confirmation
- Motion effects, accessible labels, SEO metadata and lazy-loaded product images

## Payment & launch notes
Checkout is a **demo payment flow** and does not charge customers or collect/store card data. For live payments, integrate Razorpay Checkout (or another payment provider) through a secure backend: create an order server-side, verify provider signatures server-side, and never trust a client-only success state. Add backend inventory, shipping, tax, order persistence, privacy/terms, and transactional email before production launch.

Product and brand details are illustrative. Photography uses remote Unsplash image URLs and requires an internet connection. Replace with licensed brand photography and verify each image URL before launch.
