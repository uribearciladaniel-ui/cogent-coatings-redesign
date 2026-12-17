# 6. Safe Production Migration Tool (with Rollback)

**Tools:** PHP, WP-CLI, MySQL, JSON

Replacing the production database was not an option: it holds real orders and subscriptions. Instead I built a **migration tool** that applies only the design changes.

## Exporter (`export.php`)

Builds a package with a `manifest.json` and the media: 20 pages, 16 updated products (text, images, and specs only, never prices or stock), 6 new Pro Kit products, 10 featured products, 424 images (3,174 files, 387 MB), the ACF field group, the Fluent Forms form, custom CSS, menus, and settings.

## Importer (`cogent-migrate.php`, ~1,100 lines, run with WP-CLI)

| Phase | What it does |
|---|---|
| `check` | Shows the plan without changing anything |
| `prepare` | Adds items that visitors cannot see yet |
| `switch` | Switches to the new design |
| `rollback` | Returns to the previous design |
| `status` | Shows what has been done |

## Safety guarantees

- Every write goes through a **guard function** that only accepts pages, products, variations, attachments, and CSS. Orders, customers, subscriptions, coupons, and reviews cannot be touched.
- **Backup of every value before it changes**, saved to disk step by step.
- Counts orders, users, subscriptions, and reviews before and after. If any number drops, it **rolls back automatically**.
- **Conflict detection:** if a page or product was edited in production after the copy was taken, it is skipped unless told otherwise.
- Media and product IDs are remapped between environments.

## Verifier (`verify.php`)

Compares the site after the switch against the local design.

## Simulation on a production copy

- 3 full cycles of check → prepare → switch → verify → rollback.
- **106/106** checks identical to the local site.
- Orders, customers, subscriptions, and notes kept an **identical content fingerprint** before and after (not just identical counts).
- A failure forced halfway through the switch triggered the **automatic rollback**, and the site was left intact.
- The simulation found 4 bugs, which I fixed before delivery.

Step-by-step deployment documentation (`LEEME.md`) is included with the tool.
