# 1. Full Site Redesign (Divi → Custom Storefront Child Theme)

**Period:** April – November 2026 · **Status:** finished and tested locally; the production migration is ready and waiting on hosting access.
**Tools:** WordPress 6.9, WooCommerce 10.7, PHP 8.2, MySQL 8.0, Storefront, ACF, WPC Composite Products, Subscriptions for WooCommerce, Fluent Forms, FiboSearch, UPS Shipping, Stripe / PayPal, JavaScript (vanilla + jQuery), CSS, Python (rembg), WP-CLI, LocalWP

## Context

The original site was built with **Divi**: dated design, content laid out with shortcodes, and a generic product page. The store is live and takes real orders every day, so the whole redesign was built in a local copy of the site.

I rebuilt the entire front end as a **custom child theme on Storefront**, following a design system of my own. Own code in the theme: ~2,900 lines of PHP, ~250 KB of CSS across 9 stylesheets, and 3 JS scripts.

Related write-ups: [Pro Kit subscription logic](04-pro-kit-subscription.md) · [Front Desk payment method](05-front-desk-gateway.md) · [Safe production migration](06-safe-production-migration.md)

## Design system

Defined as CSS variables in `style.css` and reused in every stylesheet:

- **Palette:** background `#FAFAF7`, surface `#FFFFFF`, text `#1A1A1A`, borders `#E5E5E0`, industrial blue accent `#2B4C7E`, brand red `#FF4337`, plus success and error colors.
- **Type:** Inter, tight tracking on headings (-0.02em), 1.6 line-height on body text.
- **Shapes:** 8px / 4px radii, pill shape only for chips and badges. No shadows or gradients. "Industrial-professional" look (references: Linear.app and McMaster-Carr).
- **Mobile-first** with `min-width` media queries and touch targets of at least 44–48px.
- **Dark brand canvas** (`body.cogent-dark`): `#1A1A1A` background with the Logo Guide curves in an SVG declared once as a CSS variable (`--cg-swoosh`). Used on content pages and deliberately left off cart, checkout, and My Account so the payment flow is never at risk.
- **Conventions:** `cogent_` prefix for PHP functions, `cogent-` BEM classes (`cogent-pp__gallery-main`), and consistent escaping (`esc_html`, `esc_attr`, `esc_url`, `wp_kses_post`).

## Theme architecture

- **Parent theme changed from Divi to Storefront:** lighter and more WooCommerce-compatible. Divi stays installed so the change can be reversed.
- **Per-page CSS/JS loading:** each stylesheet (home, product, archive, checkout, about, contact, SDS, training) loads only where it is used, with declared dependencies (e.g. the product JS depends on `wc-add-to-cart-variation`).
- **Custom header and footer** in `template-parts/`, replacing Storefront's hooks.
- **WooCommerce template overrides only where needed** (`content-single-product`, `content-product`, `cart/cross-sells`); everything else uses hooks and filters.
- **No sidebar** on the public site; full-width layout.
- **Single source for categories:** one function defines the 8 visible categories and feeds both the home grid and the header dropdown, so launch only needs the slugs changed in one place.

## Pages and templates

### Header and footer
- Logo, search (inline on desktop, overlay on mobile, rendered once), account, and a cart counter that **updates over AJAX** (WooCommerce fragments).
- Secondary navigation with Categories and Training dropdowns, a mobile hamburger menu, phone number, and Spanish link. Accessible JavaScript for the dropdowns, which reset when the viewport switches to desktop.
- Footer with brand, contact details, social links with custom SVG icons, legal links, and copyright.

### Home (`front-page.php`, ~1,060 lines)
Hero carousel · trust bar ("Trusted by 2,000+ refinishers", "25+ years in business") · **Quick Reorder** cards with direct add-to-cart for repeat professional buyers · category grid · **Shop by Job Type** · featured products · training block.

### Product page (`content-single-product.php`, ~37 KB)
- Two-column layout with breadcrumb, main image plus thumbnail strip, and accessible tabs (Description / Technical specs) with `aria-selected`.
- **Quick spec chips driven by ACF:** mix ratio, pot life, coverage, dry time, and temperature range, plus SDS PDF, video, and compatible products.
- **Auto-generated variation selectors** (`cogent_render_variation_selectors`):
  - Up to 10 options: segmented button group. More than 10: styled native dropdown.
  - They stay in sync with WooCommerce's hidden `<select>` by firing `change` events, so WooCommerce still resolves `variation_id` and nothing breaks.
  - Special UI for enamel colors: base color buttons and a **custom color modal**.
  - Case-insensitive fallback when the slug does not match the `<option>` value.
- **Custom AJAX add-to-cart** (`?wc-ajax=cogent_add_to_cart`) for simple, variable, and subscription products, with no page reload.
- **"Pros Also Buy" recommendations** with a 3-level fallback chain (curated upsells/cross-sells → same category or tag → featured, best sellers, or any product). Filters out duplicates and out-of-stock, unpublished, or hidden products.
- **Real reviews only:** shows genuine WooCommerce reviews and hides the section when there are none. I removed the made-up reviews and testimonials from the original design.

### Category archive
- Redesigned product cards, **best sellers first** by default.
- Categories show only directly assigned products, matching the live site. Solved with the `parse_tax_query` hook, because the usual WooCommerce filter never reaches that query.
- The Shop page redirects home: browsing goes through curated categories.

### Cart and checkout
- Cross-sells moved below the cart + totals block and limited to 3. After add-to-cart the user stays on the product page (overriding the redirect stored in the database).
- **Checkout redesigned with CSS only** (~29 KB), scoped to `body.woocommerce-checkout`, without touching templates or field names, so there is no risk to Stripe, PayPal, or UPS.
- The "Place order" button shows the **current total** and re-syncs on every `updated_checkout` (shipping change, coupon, etc.).

### Content pages
- About Us, Contact Us (Fluent Forms in a card), SDS Sheets, Professional Bathtub Refinishing Training, Qualifications of a TubKlass Refinisher, Pro Tips (accordion with 6 guides), and a new Terms and Conditions page.
- **Automatic cleanup of leftover Divi content:** filters that strip old Divi shortcodes, the `facebooktwitteryoutubeinstagram` junk text left by Divi's Social Follow module, and duplicate titles when the content starts with a heading equal to the page title.

### Other details
- "Call for order" mascot sticker, fixed in the corner on desktop only, with an accessible `aria-label`.
- **Attribute search in FiboSearch (free version):** searching "China White" returns the enamel that comes in that color. This is a Pro feature that I added by extending one of the plugin's filters.

## Product images

- **Python pipeline with rembg** (AI background removal) across the whole catalog:
  - Phase 1: batch-processes the product images read from the database.
  - Phase 2: applies only the approved ones (with an exclusion list), keeps the original as `.orig`, updates the path and MIME type in MySQL, regenerates WordPress metadata, and writes a change inventory.
- Full database backup before the media fix. Custom category images and hero SVGs.

## Security review

Audited the site copy and the installed plugins. A production malware scan and a review of admin users are the first step of the launch plan, along with removing unneeded or abandoned plugins.

## Timeline (from file dates)

| Month (2026) | Work |
|---|---|
| April | Site cloned to local, first child theme, design system, ACF fields |
| May | Checkout, AJAX product page, Front Desk gateway, cross-sells, About, Contact, Training, Qualifications, rembg image pipeline, Pro Kit fix |
| September | About, Contact, and category pages refined |
| October | New header and footer, SDS Sheets, dark brand canvas, Pro Tips, Pro Kit pricing and shipping model |
| November | Final home and product page, fake reviews removed, slug-based IDs, migration tool and full simulation |

## Why it matters

The store gets a modern, fast, mobile-first front end built on WooCommerce hooks rather than a page builder, and the whole redesign was done without putting sales, order history, or customer accounts at risk.
