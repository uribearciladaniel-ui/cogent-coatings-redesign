# Cogent Coatings — WooCommerce Redesign & Maintenance (Case Study)

*[Leer en español](README.es.md)*

Case study of my work as the primary technical resource for **cogentcoatings.com**, a live U.S.-based WooCommerce store (~1,600 orders, ~200 products), from 2024 to the present.

> **Note:** This is a live client site. This repository is documentation only. It contains no client source code, credentials, database exports, or customer/order data.

## My role

- Primary technical resource for the store: troubleshooting, maintenance, and updates.
- Worked directly with the owner to prioritize requests, with a high degree of autonomy.
- Kept versioned technical documentation and deployment checklists for every change.

## Projects in this case study

| # | Project | Summary |
|---|---------|---------|
| 1 | [Full site redesign](docs/01-staging-redesign.md) | Rebuilt the whole front end as a custom Storefront child theme (Divi → Storefront) with its own design system, product page, checkout, and content pages. Now live on the store (built April – November 2026). |
| 2 | [Subscription product fixes](docs/02-subscription-fixes.md) | Fixed add-to-cart validation, shipping quotes that failed, and hidden products showing up in reorder lists. |
| 3 | [Post-migration cleanup](docs/03-post-migration-cleanup.md) | Fixed images (132 records, 375 thumbnails), the cart page, category pages, and the checkout layout after a migration and theme change. |
| 4 | [Pro Kit subscription logic](docs/04-pro-kit-subscription.md) | Size-based pricing, correct recurring charges, per-box UPS shipping with credits, and the full kit carried into every renewal. |
| 5 | [Front Desk payment method](docs/05-front-desk-gateway.md) | Custom staff-only gateway that records in-person payments as paid orders. |
| 6 | [Safe production migration](docs/06-safe-production-migration.md) | WP-CLI tool that ships only design changes, with per-step backups and automatic rollback. 106/106 checks on a production copy, orders and subscriptions untouched. |

## How I work

1. **Reproduce:** confirm the problem on the live site and in staging, using browser DevTools.
2. **Find the root cause:** trace the failure to its source, whether settings, data, scripts, or theme, instead of patching the symptom.
3. **Protect the data:** back up the database before every bulk change, and make risky changes in staging first.
4. **Fix and verify:** test end to end with real test orders through cart, checkout, and shipping.
5. **Document:** record each change in versioned documentation and the deployment checklist.

AI tools (Claude, Claude Code) help me diagnose problems and write diagnostic scripts faster. I review and test everything they produce before it reaches the store.

## Tech

PHP 8.2 · WordPress (hooks, filters, child themes, WP-CLI) · WooCommerce (gateways, cart, shipping, subscriptions, HPOS) · Storefront · ACF · WPC Composite Products · Fluent Forms · FiboSearch · UPS · Stripe / PayPal · JavaScript / jQuery / AJAX · CSS (BEM, variables, mobile-first) · MySQL · Python (rembg) · LocalWP · Browser DevTools

## Contact

**Daniel Uribe**, WordPress / WooCommerce Developer · New Jersey
uribearciladaniel@gmail.com · Bilingual (English/Spanish)
