# Velvet Cart — Online Store Demo Website

**Niche:** Online store / e-commerce (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Live URL pattern:** https://muhammadaliprofser.github.io/store-demo/
**Note:** All store name, products, prices, reviews and the phone number 0300-1234567 are sample/demo content, clearly labelled on the site ("Demo website — sample content").
**Credit:** Demo website by Muhammad Ali — Web Developer

> **Note:** This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

> **Language:** All website copy is in professional English. Prices are in Pakistani rupees (Rs).

> **Colour palette — bold professional mix: Dusty Purple + Charcoal + Gold:** dusty purple primary `#6b5578` / deep plum `#4a3a56` / darkest `#2a2036`, charcoal `#232028` / `#35313d` for the trust strip, footer and countdown, antique gold `#c9a24b` with deep gold `#8a6414` for prices, eyebrows and gold buttons, bright gold `#e3c47c` on dark surfaces, soft lilac background `#f6f2f8`. Bold but natural grading — no neon, no garish gradients; solid professional buttons with a 3D press shadow. Muted green `#1e7a4c` is used only as the functional WhatsApp/success colour, brick red `#b3372f` only for errors and hold-to-delete actions. All text pairs verified WCAG AA (4.5:1 or better) in both light and dark themes.

## Pages (hash navigation, zero dead links)

- **Home** — layered 3D hero (headline, photo and both CTAs visible in the first screen), floating glass cards, animated counters, fan-out category cards, trending drag-scroll rail, bento "Why Velvet Cart" grid, best sellers, review rail with avatars, FAQ accordion, newsletter signup.
- **Shop** — 14 products with real photos, category filter tabs with a gliding pill, expanding header search, sorting (price, name, discount), quick-view modal, favourites, designed empty state.
- **Offers** — three offer cards, live countdown to Sunday midnight, biggest-discount grid.
- **Favourites** — heart-saved products persisted in `localStorage`, with an empty state.
- **About** — story, swipe/drag photo gallery, trust cards, FAQ.
- **Contact** — call/WhatsApp, address with Google Maps link, opening-hours table, validated contact form with spam honeypot, and "My Orders" list with hold-to-confirm delete.
- **Checkout** — order summary, delivery form with validation and honeypot, payment method radio cards, custom agree checkbox, button-to-progress placing flow, order confirmation with order number, WhatsApp order with the cart prefilled.

## Store features (all working)

- Product grid with real Unsplash photos (compressed `w`/`q` parameters, lazy loading, alt text, gradient fallback if a photo fails; all 24 photo URLs verified HTTP 200 on 2026-12-26).
- Category filter tabs with pill-glide animation; expanding search that filters live and jumps to the shop.
- Product quick-view modal (specs, rating, quantity picker, add to cart, favourite).
- Cart drawer: add/remove, quantity steppers, subtotal, delivery fee (free over Rs 5,000, otherwise Rs 250), totals, persisted in `localStorage`.
- Checkout form validation with inline errors, spam honeypot, spinner + progress bar, saved order history.
- WhatsApp ordering with the full cart, totals and blank name/city/address lines prefilled.
- Favourites with a liquid heart animation, saved in `localStorage`.
- Offers section with a real countdown; toast notification stack; hold-to-confirm delete for cart items and saved orders (keyboard Enter/Space also works).

## Design and interaction details

- 3D depth: tilted hero photo with pointer parallax, floating glass cards, tilt product cards, 3D press buttons, magnetic main CTA (desktop fine-pointer only).
- Sticky compact header, mega menu for shop categories (closes on link click, Escape, outside click or toggle), mobile nav, breadcrumbs on inner pages, scroll progress bar.
- Dark/light mode toggle with squash animation, saved in `localStorage` and shared by privacy/terms/404.
- Skeleton loading with smooth handoff on product grids; fluid typography with `clamp()`; spacing/gutter tokens; visible focus rings; scroll-snap rails with drag-scroll; ghost buttons; custom checkbox and radio cards; fieldset legends on forms; radial quick-action menu (WhatsApp / Call / Shop) replacing floating buttons; slim full-width cookie strip, delayed, never covering the headline or CTAs.
- Scroll-driven reveal (view-timeline with IntersectionObserver fallback), number counters, fan-out category cards.
- Fully responsive (breakpoints 1024 / 820 / 560), `prefers-reduced-motion` respected.

## Skill-pack ideas used (routers read for ideas only; no repo code copied or run)

- **mengto-3d-web-skills** — layered 3D hero, floating glass cards, tilt cards, scroll-driven reveal.
- **agami-design-skills** — designed-not-generated hierarchy, one clear CTA per view, authored motion (pill glide, liquid heart, toast stack).
- **oil-ui** — single design north star (dusty purple + charcoal + gold), restraint in labels and badges.
- **ui-ux-pro-max** — WCAG AA contrast, 44px touch targets, focus rings, design tokens, responsive breakpoints.
- **walk-in** — first screen puts the visitor inside the store (real store photo, floating delivery/payment cards) instead of a plain banner.
- **marketing-skills** — offer framing, trust counters, reviews, FAQ objection handling, WhatsApp conversion path, SEO meta/OG/JSON-LD structure.

## File checklist

| File | Status |
| --- | --- |
| `index.html` | Done — full store, all pages and features |
| `privacy.html` | Done — matching colours, English, favicon, dark mode |
| `terms.html` | Done — matching colours, English, favicon, dark mode |
| `404.html` | Done — matching colours, English, favicon, dark mode |
| `sitemap.xml` | Done — valid XML, absolute URLs |
| `robots.txt` | Done — allows all, points to sitemap |
| `favicon.svg` | Done — gold cart on plum |
| `og-image.svg` | Done — 1200×630 social preview |
| `README.md` | This file |

Meta title/description, canonical, Open Graph and Twitter tags with absolute URLs, JSON-LD `OnlineStore` schema, and a CSP meta tag (allowing Google Fonts and Unsplash images) are in place. Analytics is a placeholder comment only — no fake measurement ID. No secrets anywhere in the folder.

## Verification (2026-12-26)

- Inline JavaScript passes `node --check`.
- HTML tag balance clean on all four pages; duplicate IDs: 0; dead links (`href="#"`): 0.
- Roman Urdu word scan: 0 hits on all pages.
- `sitemap.xml`, `favicon.svg`, `og-image.svg`: valid XML.
- Secrets scan: clean. Fake analytics ID: none.
- All 24 Unsplash photo URLs returned HTTP 200.
- Contrast ratios computed for 12 text/background pairs — all WCAG AA (lowest 5.37:1).

## Publishing notes

- Not published yet — this folder is a local preview only.
- When publishing to GitHub Pages, enable **Settings → Pages → Enforce HTTPS** so the store always loads over a secure connection.
- Before a real client launch: replace the sample name, products, prices, address and phone number, add the client's analytics ID at the placeholder comment, and build the final site on WordPress with hosting, an admin panel and a database.
