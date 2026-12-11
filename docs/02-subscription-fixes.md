# 2. Subscription Product Fixes

**Tools:** WooCommerce, WooCommerce Subscriptions, shipping settings, Browser DevTools

Customers buying subscription products ran into three separate problems. I traced each one to its root cause.

## Issue 1: Add-to-cart validation mismatch

- **Symptom:** subscription products would not add to the cart correctly.
- **Cause:** a mismatch in add-to-cart validation for subscription products.
- **Result:** fixed the validation and confirmed it with test orders.

## Issue 2: Shipping failed to quote

- **Symptom:** checkout showed no shipping rate for subscription products, so customers could not finish their order.
- **Cause:** traced to the **product weight** and the **shipping settings**.
- **Result:** corrected the configuration, and shipping now quotes at checkout.

## Issue 3: Hidden internal products in reorder lists

- **Symptom:** internal products that should be hidden showed up in customers' reorder lists.
- **Result:** removed them from the lists customers see.

## Verification

Each fix was tested end to end with test orders through cart, checkout, and shipping, then recorded in the technical documentation.
