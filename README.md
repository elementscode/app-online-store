![Online Store: The storefront with its collections and featured products.](.github/online-store.png)

# Online Store

An open source online store for a small shop that sells physical products, with a catalog of size and grind variants, a cart, card checkout and an admin dashboard. Use the online store as it is, or ask an AI agent such as Claude Code for each change your business needs.

**[Run the online store on your machine](https://elements.dev/apps/online-store)**

The app's code is open source and MIT licensed. You pay for the Elements tooling, and a free trial gets you started. Need help? Write to hello@elements.dev.

## Features

- **Catalog.** Shoppers browse products by collection. Each product has photos, tasting notes and variants by size and grind, each variant with its own price.
- **Cart.** A shopper adds variants to the cart and changes quantities. The cart stays in the shopper's browser until checkout.
- **Card checkout.** A shopper pays by card through Stripe. In development, a test checkout page stands in for Stripe.
- **Stock counts.** The product page shows how many of a variant are left, and shows sold out when none remain. An order that is not paid in time returns its items to stock.
- **Order emails.** The shopper gets an email when an order is paid and another with the tracking number when the order ships. A shopper can also look up an order by number and email.
- **Admin dashboard.** The shop owner signs in to see sales for today, this week and this month, then marks orders shipped or refunds them. The owner also edits products, variants and photos.

## Elements

You continue building the online store with your own AI agent and the Elements tooling.

Elements is a build server, full stack framework, Postgres database and deployment, engineered as one system. This online store is built with these parts of Elements:

- **Live tables.** Stock counts on product pages and the order list in the admin change on every open page when an order comes in.
- **Channels.** The dashboard receives a message when an order is placed and updates its totals and chart.
- **Sign-in and sessions.** The shop owner's account protects the admin pages.
- **Jobs and cron.** A background job sends each order email, and a job that runs every five minutes releases the stock held by unpaid orders.
- **RPC functions.** The browser calls server functions directly, such as the function that creates the Stripe checkout session.
- **File uploads.** The shop owner uploads product photos from the product editor.

The build server checks the agent's work as the agent builds: it type checks the server and browser code, applies migrations and reports each error to the agent. A security mistake, such as calling a server-only function from the browser, is a compile error. The agent reads the report and fixes its own mistakes before it tells you a feature is done. The same checks run on every feature you ask for next.
