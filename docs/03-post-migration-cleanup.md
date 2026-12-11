# 3. Post-Migration Cleanup

**Tools:** WordPress, WooCommerce, MySQL, Browser DevTools

After a migration and a theme change, several parts of the store broke. I found and fixed each one.

| Problem | What I did | Result |
|---------|------------|--------|
| Broken product images | Corrected the image records and regenerated thumbnails | **132** image records fixed, **375** thumbnails regenerated |
| Empty cart page | Found why the cart page showed nothing and fixed it | Cart works again |
| Category pages | Fixed a misconfiguration at the database level | Category pages show the right products |
| Checkout layout | Fixed the layout that collapsed when error messages appeared | Checkout stays usable when errors show |

## Product audit

After the cleanup, I audited **53** product listings and reported:

- **29** broken image links
- **18** empty or thin product descriptions

## Safety

Database backups were taken before every bulk change, and every fix was checked with end-to-end test orders.
