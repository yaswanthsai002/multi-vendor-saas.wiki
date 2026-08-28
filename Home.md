# 1. Home

Replace the current **Home** page with:

# Multi-Vendor SaaS

A multi-vendor commerce platform that enables customers to discover and purchase products through a shared marketplace while giving vendors the ability to operate their own independent storefront.

The platform is designed around a shared identity and commerce foundation rather than separate applications for every vendor. Customers can use the same account across the marketplace and vendor storefronts, while vendors manage their products and platform presence from a centralized vendor experience.

The current implementation focuses on building a production-oriented POC with a clear domain model, explicit architectural boundaries, and room for future storefront evolution.

## Product Direction

The platform has two primary commerce channels:

### Marketplace

A shared marketplace where customers can discover and purchase products from multiple vendors.

A marketplace cart may contain products from multiple vendors, and checkout creates a single parent order containing the purchased items.

### Vendor Storefront

A vendor may optionally operate one independent storefront.

The storefront represents an additional commerce channel for the vendor rather than a replacement for the shared marketplace.

A vendor's products may appear:

* only in the marketplace
* only in the vendor storefront
* in both
* or remain hidden from customer-facing channels

For the POC, storefronts are addressed through vendor-specific subdomains.

The detailed implementation and customization model for storefronts is intentionally not yet defined.

## Current Product Status

The project foundation has been established.

Completed work includes:

* pnpm monorepo setup
* frontend and API applications
* shared database package
* PostgreSQL development environment using Docker
* Drizzle ORM and migration setup
* repository tooling
* linting and formatting
* Git hooks
* CI workflow
* initial product and domain documentation

The next phase focuses on:

1. Brand identity
2. Design system
3. Screen inventory
4. Screen design
5. Database schemas
6. Core API and application development

---

# Documentation

## Product

* **[Product & Vision](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Product-&-Vision)** — The problem, product direction, commerce channels, and long-term vision.
* **[POC Scope](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/POC-Scope)** — What is included in the current implementation and what has intentionally been deferred.

## Domain

* **[Users, Roles & Identity](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Users,-Roles-&-Identity)** — Shared identity, customer/vendor/admin roles, and role-specific profiles.
* **[Domain Model](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Domain-Model)** — Core business entities, relationships, ownership, carts, products, storefronts, and reviews.
* **[Order & Checkout Lifecycle](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Order-&-Checkout-Lifecycle)** — Cart handling, checkout, order creation, stock updates, and idempotency.
* **[Authentication & Authorization](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Authentication-&-Authorization)** — Authentication boundaries and authorization rules across the platform.

## Engineering

* **[Architecture & Technical Direction](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Architecture-&-Technical-Direction)** — Application structure, technology choices, and technical boundaries.
* **[Development Roadmap](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Development-Roadmap)** — Development milestones and current progress.
* **[Future Scope & Evolution](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Future-Scope-&-Evolution)** — Product and architectural capabilities intentionally deferred beyond the current POC.