# ASNR Commerce

A responsive e-commerce storefront and store management dashboard, built with React, TypeScript, and Vite.

## Run locally

1. Install Node.js 20 or newer.
2. Run `npm install`.
3. Run `npm run dev` and open the local URL Vite prints.

## Included

- A complete shopper-facing storefront with category navigation, product search, product details, saved items, cart quantities, shipping progress, and demo checkout.
- An owner dashboard with sales overview, order management, product catalog, customer list, analytics, and store settings.
- Browser persistence for catalog edits, order status updates, cart contents, and saved items.
- Browser-level workflow tests for store management, checkout, persistence, and responsive navigation.
- Owner sign-in for Siva and an Indian product catalog priced in rupees.

This demo stores data in the current browser with `localStorage`. Sign-in is a local demo screen, not server-backed authentication. A production store will also need a database, server-side API, secure authentication, payment processing, image storage, email delivery, and fulfillment integrations. Checkout creates a local order and does not charge a payment method. The order history starts empty.

For the local demo sign-in, use `siva@asnr.in` and any password with at least six characters.

## Run the browser tests

Run `npm test`. Playwright starts the Vite app, exercises the main storefront and admin workflows in Chromium, then writes a report to `playwright-report/`.
