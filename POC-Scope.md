## Purpose

The POC focuses on building a complete core commerce flow across three primary platform areas:

* customer and marketplace
* vendor operations
* administration

The architecture also establishes a path toward vendor storefronts.

The detailed storefront implementation is intentionally deferred.

---

# Included in the POC

## 1. Identity and Access

The platform supports a shared user identity.

Users may hold one or more roles:

```text
CUSTOMER
VENDOR
ADMIN
```

A user initially exists as a customer when they sign up.

Additional roles may be granted through platform workflows.

Examples:

```text
Customer
    ↓
Admin onboards as Vendor
    ↓
Customer + Vendor
```

or:

```text
Customer
    ↓
Admin grants administrative access
    ↓
Customer + Admin
```

Users are not required to create separate accounts for different platform roles.

---

## 2. Customer Profile

Customers can:

* manage their profile
* manage addresses
* browse products
* manage carts
* place orders
* view order history
* create reviews based on completed orders

Customer-specific information belongs to a dedicated customer profile rather than directly to the shared user entity.

---

## 3. Vendor Management

Vendors are managed as first-class platform entities.

A vendor can:

* manage business/profile information
* manage products
* manage relevant order items
* participate in the marketplace
* optionally own one storefront

The POC does not support multiple stores per vendor.

The `Store` entity is not part of the current domain model.

---

## 4. Product Management

Vendors can:

* create products
* edit products
* manage stock directly on the product
* pause or activate products
* control product visibility

Products belong directly to vendors.

```text
Vendor
    └── Products
```

Inventory is intentionally kept simple in the POC.

Stock is stored directly on the product.

A dedicated inventory domain may be introduced later.

---

## 5. Product Visibility

Products support four visibility states:

```text
MARKETPLACE_ONLY
STOREFRONT_ONLY
BOTH
HIDDEN
```

Visibility determines where a customer can discover a product.

---

## 6. Marketplace

Customers can:

* browse products from multiple vendors
* search for products
* view product details
* add products to a marketplace cart

The marketplace cart may contain products from multiple vendors.

---

## 7. Cart

Carts are scoped to a shopping context.

A customer can have:

```text
One Marketplace Cart
+
One Cart per Storefront
```

Conceptually:

```text
Customer
├── Marketplace Cart
├── Vendor A Storefront Cart
├── Vendor B Storefront Cart
└── Vendor C Storefront Cart
```

A marketplace cart can contain products from multiple vendors.

A storefront cart is associated with one storefront context.

---

## 8. Checkout

Checkout converts the current cart into a parent order.

The process includes:

1. validating the cart
2. validating product availability
3. validating stock
4. calculating totals
5. snapshotting required data
6. creating the order
7. creating order items
8. decrementing stock
9. finalizing the cart

The process must execute atomically.

If any critical step fails, the transaction must not leave partial order or stock changes behind.

---

## 9. Orders

The customer sees a single parent order.

For example:

```text
Order #123

Product A — Vendor A
Product B — Vendor B
Product C — Vendor C
```

The customer does not see artificially split orders unless a future product requirement makes that necessary.

Vendor management is based on the order items relevant to that vendor.

The POC does not introduce a separate `VendorOrder` entity.

---

## 10. Idempotency

Checkout supports idempotency.

Repeated submission of the same logical checkout request must not create duplicate orders.

Idempotency is treated as part of the checkout boundary rather than an optional later optimization.

---

## 11. Reviews

A review is associated with an order item.

A customer may review the same product multiple times if the product was purchased in separate orders.

However, the same order item cannot be reviewed more than once.

Conceptually:

```text
Order 1
└── Product A
    └── Review allowed once

Order 2
└── Product A
    └── Review allowed once
```

---

## 12. Administration

Administrators can manage:

* vendors
* vendor onboarding
* administrative users
* platform-level product visibility or moderation
* platform-level operational views

The exact breadth of administration tooling will remain constrained to what is necessary for the POC.

---

# Storefront Scope

The domain includes an optional storefront:

```text
Vendor
    └── Storefront (0..1)
```

For the POC:

* storefronts are associated with vendors
* storefront URLs use subdomains
* storefronts use the shared platform identity
* storefront carts are isolated from marketplace carts
* storefront products belong to the associated vendor

The detailed storefront UI, layout model, customization model, and implementation architecture are intentionally not yet frozen.

---

# Intentionally Deferred

The following are outside the immediate POC:

* custom domains
* advanced storefront customization
* visual page builders
* drag-and-drop storefront editing
* multi-store vendors
* dedicated inventory management
* payment provider integrations
* shipping provider integrations
* tax engines
* advanced fulfillment workflows
* vendor-specific analytics
* recommendations
* promotions and discount engines
* advanced search infrastructure
* multi-currency
* multi-region support

These are not rejected features.

They are deferred to avoid building abstractions without concrete requirements.