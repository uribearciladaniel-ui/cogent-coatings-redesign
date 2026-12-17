# 4. Pro Kit Subscription Logic

**Tools:** PHP, WooCommerce, WPC Composite Products, Subscriptions for WooCommerce, UPS Shipping, HPOS

A composite kit (WPC Composite Products) sold as a subscription (Subscriptions for WooCommerce). The two plugins were never designed to work together, which made this the most complex part of the redesign.

## Pricing model

- Client spec (October 2026): price depends on kit size (10 / 20 / 30 / 40 tubs). Regular price is the material price; sale price is the subscription kit price.
- Frequencies (weekly, every two weeks, monthly) cost $0 and only set the interval and the 12-month term.
- Size labels show the calculated saving, e.g. "10-Tub Kit — $251.80 (Save 5%)".

## Moving the price to the subscription line

- **Problem:** the subscription plugin charges renewals using the price of the frequency line, but the price lived on the size component.
- **Fix:** move it to the frequency line after WPC calculates prices (priority 10000). The cart total stays the same and the recurring amount becomes correct. The function is idempotent.

## Shipping

- One 28 lb box per 10 tubs. The quantity is multiplied only in the copy of the package used to calculate shipping, so UPS quotes each box as a separate parcel.
- A **shipping credit** per shipment (10 → $0, 20 → $20, 30 → $40, 40 → $60), never below $0.

## Complete renewals

- **Problem:** the plugin only re-added the frequency line, so renewal orders lost the kit and its components.
- **Fix:** a hook copies the kit into each renewal order before charging (works with HPOS, posts storage, and PayPal IPN), with $0 lines so the amount does not change, and keeps the same shipping for all 12 months.

## Validation bug

- **Symptom:** the kit could not be added to the cart.
- **Cause:** the plugin sanitizes component keys with a regex that strips underscores (`k_color` → `kcolor`), so they never matched the keys stored in the database. Diagnosed with logging.
- **Fix:** apply the same normalization to the stored keys. Unlike the earlier one-time key rename, this fix survives any edit of the product in wp-admin. (See also [Subscription product fixes](02-subscription-fixes.md).)

## Robustness

- "Sold individually" enforced through a filter instead of product meta (wp-admin kept wiping it).
- Native dropdown instead of ddslick, which failed and left the required field empty. Removed the "1 ×" prefix from the options.
- **IDs resolved by slug** (`pro-kit`, `bathtub-count`), so the same code runs in local, staging, and production without edits.
