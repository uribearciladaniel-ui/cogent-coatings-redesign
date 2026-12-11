# 1. Full Site Redesign in Staging

**Status:** In progress · **Tools:** LocalWP, WordPress, WooCommerce, MySQL

## Context

The store is live and takes real orders every day. A redesign done directly on production could break checkout or affect customer and order data.

## Approach

- **Local staging environment:** the whole redesign is built in a local copy of the site in LocalWP, so the live store keeps running normally.
- **Backups before bulk changes:** I back up the database before any bulk change, such as mass product edits or settings updates, so I can always roll back.
- **Deployment checklist:** each change is listed and checked before it goes live, so nothing gets missed when staging is moved to production.
- **Versioned documentation:** every decision and change is recorded so the owner, or the next developer, can follow what was done and why.

## Why it matters

The redesign can move forward without putting sales, order history, or customer accounts at risk.
