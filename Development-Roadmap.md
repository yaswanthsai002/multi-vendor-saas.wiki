## Overview

The development roadmap prioritizes building a working vertical slice before adding complexity.

The goal is not to finish every possible feature.

The goal is to create a functioning multi-vendor commerce system that demonstrates solid engineering decisions and provides a foundation for future evolution.

---

# Phase 1 — Project Foundation

**Status: Completed**

Completed work includes:

* Monorepo setup.
* pnpm workspace configuration.
* Next.js application setup.
* Node.js and Express.js API setup.
* PostgreSQL through Docker.
* Drizzle setup.
* Database package.
* Development scripts.
* ESLint.
* Prettier.
* Git hooks.
* CI quality and build checks.

At this stage, the project foundation is ready for feature development.

---

# Phase 2 — Database & Core Domain

Define and implement the initial database schema.

Primary entities include:

```text
User
Customer
Vendor
Store
Product
Address
Cart
CartItem
Order
VendorOrder
OrderItem
Review
IdempotencyKey
```

Work includes:

* Drizzle schemas.
* Entity relationships.
* Database constraints.
* Initial migrations.
* Local database verification.

The goal is to establish the domain foundation before building feature APIs.

---

# Phase 3 — Authentication & Authorization

Implement:

* User registration.
* Email and password authentication.
* Google Sign-In.
* Authenticated sessions/tokens.
* Role-based authorization.
* Resource ownership checks.

Initial supported roles:

```text
CUSTOMER
VENDOR
ADMIN
```

The goal is to establish a secure foundation for role-specific features.

---

# Phase 4 — Admin & Vendor Management

Implement the minimum administrative workflow required to onboard vendors.

Admin capabilities include:

* View users/vendors.
* Create or onboard vendors.
* Manage vendor status.

Vendor capabilities include:

* Access vendor functionality.
* Manage vendor information.

The vendor lifecycle should support a vendor existing before a store is created.

---

# Phase 5 — Store & Product Management

Implement vendor commerce management.

Features include:

* Store creation.
* Store lifecycle management.
* Product creation.
* Product updates.
* Product soft deletion.
* Product restoration where supported.
* Stock management.

The POC restricts the vendor UI to one active store while the schema remains capable of supporting multiple stores.

---

# Phase 6 — Customer Storefront

Implement the customer-facing experience.

Features include:

* Browse products.
* View product details.
* Browse marketplace products.
* View store-specific products.
* Product availability handling.

Authentication is not required for browsing.

Authentication becomes necessary when the customer performs protected operations such as checkout.

---

# Phase 7 — Cart & Checkout

Implement:

* One active cart per customer.
* Add products to cart.
* Update quantities.
* Remove products.
* Multi-vendor carts.
* Checkout validation.
* Atomic transactions.
* Stock concurrency protection.
* Parent orders.
* Vendor orders.
* Order item snapshots.
* Shipping address snapshots.
* Idempotency.

This is one of the most important phases of the POC.

---

# Phase 8 — Order Management & Reviews

Implement customer and vendor order workflows.

Customer capabilities:

* View orders.
* View vendor-level order details.
* Track order status.

Vendor capabilities:

* View relevant vendor orders.
* Update fulfillment status.

Review capabilities:

* Review eligible purchased products.
* One review per eligible order item.
* Edit reviews.
* Delete reviews.

---

# Phase 9 — Server-Sent Events

Introduce SSE where real-time server-to-client updates provide value.

Potential initial use cases:

* New order notifications for vendors.
* Order status updates.

The goal is to introduce a meaningful real-time capability without unnecessarily building a complex event architecture.

---

# Phase 10 — Deployment

Deploy the working POC.

Initial direction:

```text
Frontend
→ Vercel

API
→ Render

Database
→ Supabase PostgreSQL

Object Storage
→ Supabase Storage
```

Deployment work includes:

* Environment configuration.
* Production database setup.
* Migration strategy.
* Production API configuration.
* Frontend configuration.
* CORS and security configuration.
* Object storage integration.

---

# Phase 11 — Stabilization

Before expanding the product, stabilize the POC.

Focus on:

* Error handling.
* Input validation.
* Authorization gaps.
* Edge cases.
* Checkout reliability.
* Database constraints.
* API consistency.
* Basic automated tests.
* Production issues discovered during deployment.

The goal is to improve correctness before introducing new features.

---

# Phase 12 — Product Evolution

Only after the POC is stable should additional capabilities be considered.

Potential next steps include:

```text
Product Variants
Inventory Management
Multi-Store Vendors
Vendor Teams
RBAC
Custom Permissions
Vendor Applications
Payments
Seller Payouts
Coupons
Notifications
Analytics
Advanced Search
Recommendations
Dedicated Storefront Domains
Infrastructure Scaling
```

The next feature should be selected based on what provides the most meaningful product or engineering value.

---

# Next Milestone — Brand & Product Design

Before implementing the primary application flows, the next phase is to establish a consistent product identity and design system.

This includes:

* application and brand name
* logo direction
* visual personality
* typography
* color system
* light and dark themes
* spacing and layout rules
* component design
* interaction and motion principles
* asset strategy
* application state design

The output of this phase will be a strict design system and a complete screen inventory.

---

# Design Milestone — Screen Design

Once the design system is established:

1. identify every required application screen
2. define screen responsibilities
3. design customer-facing flows
4. design vendor workflows
5. design administrative workflows
6. define responsive behavior
7. define empty, loading, error, validation, success, and permission states

The storefront UI and implementation model remain intentionally open until the broader design direction is established.

---

# Core Implementation Milestone

After the design direction is established:

```text
Database Schemas
        ↓
Authentication
        ↓
Authorization
        ↓
Customer / Marketplace APIs
        ↓
Vendor APIs
        ↓
Admin APIs
        ↓
Frontend Integration
```

Implementation should proceed vertically through real product flows rather than attempting to build every backend capability before any usable application experience exists.