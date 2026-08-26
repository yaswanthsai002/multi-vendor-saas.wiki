# Multi-Vendor SaaS

> A full-stack multi-vendor commerce platform where vendors can operate stores and sell products, while customers can discover products, manage carts, place orders, and interact with multiple vendors through a unified platform.

## Overview

This project explores the design and implementation of a multi-vendor commerce platform intended to help vendors establish an online presence without building and maintaining their own commerce infrastructure.

The platform brings together three primary actors:

- **Admins** manage the platform and vendor onboarding.
- **Vendors** operate stores, manage products and inventory, and handle incoming orders.
- **Customers** discover products, manage carts, place orders, and review purchased products.

The project is being developed as a focused POC with a deliberately constrained scope. The goal is not to recreate a large e-commerce platform, but to build a solid foundation that can gradually evolve into a more capable product while exploring real-world full-stack engineering concerns.

## Current Status

**Status:** Active development

The project foundation is complete, including:

- pnpm monorepo setup
- Next.js frontend
- Node.js + Express.js API
- PostgreSQL
- Drizzle ORM
- Docker-based local database
- ESLint and Prettier
- Git hooks and quality checks
- CI workflow for quality checks and builds

**Current focus:** Consolidating product and engineering decisions before implementing the domain model and database schema.

## Architecture at a Glance

```text
┌──────────────────────────┐
│         apps/web         │
│                          │
│     Next.js + React      │
└─────────────┬────────────┘
              │
              │ HTTP / SSE
              ▼
┌──────────────────────────┐
│         apps/api         │
│                          │
│   Node.js + Express.js   │
└─────────────┬────────────┘
              │
              │ Drizzle ORM
              ▼
┌──────────────────────────┐
│       PostgreSQL         │
│                          │
│   Docker for local dev   │
└──────────────────────────┘
````

### Repository Structure

```text
multi-vendor-saas/
│
├── apps/
│   ├── web/        # Next.js frontend
│   └── api/        # Express.js backend
│
├── packages/
│   └── db/         # Drizzle schema, migrations and database access
│
├── .github/        # GitHub Actions and repository automation
│
├── docker-compose.yml
├── pnpm-workspace.yml
└── package.json
```

## Documentation

This Wiki captures the product, architecture, engineering decisions, and implementation approach for the project.

## Documentation

- **[Product & Vision](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Product-&-Vision)** — The problem, product direction, marketplace and storefront strategy, and long-term vision.
- **[POC Scope](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/POC-Scope)** — What is included in the current implementation and what has been intentionally deferred.
- **[Users, Roles & Identity](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Users,-Roles-&-Identity)** — How platform users, customers, vendors, administrators, and multiple roles are modeled.
- **[Domain Model](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Domain-Model)** — Core business entities, their responsibilities, and their relationships.
- **[Order & Checkout Lifecycle](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Order-&-Checkout-Lifecycle)** — Cart validation, atomic checkout, stock handling, order creation, product snapshots, retries, and idempotency.
- **[Authentication & Authorization](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Authentication-&-Authorization)** — Authentication methods, identity handling, role-based authorization, and resource ownership checks.
- **[Architecture & Technical Direction](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Architecture-&-Technical-Direction)** — Monorepo structure, application boundaries, technology choices, database direction, real-time communication, storage, and deployment strategy.
- **[Development Roadmap](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Development-Roadmap)** — Development phases, implementation order, and current project progress.
- **[Future Scope & Evolution](https://github.com/yaswanthsai002/multi-vendor-saas/wiki/Future-Scope-&-Evolution)** — Product features, architectural capabilities, and infrastructure intentionally deferred beyond the current POC.

## Current Milestone

**Current focus:** Product and engineering decision consolidation.

The next implementation phase is:

> **Domain modeling and database design**

The objective is to establish the core entities, relationships, lifecycle rules, and database constraints before implementing application features.