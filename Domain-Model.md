## Overview

The domain model is centered around:

```text
User
Customer
Vendor
Admin
Product
Storefront
Cart
CartItem
Order
OrderItem
Address
Review
```

The current POC deliberately does not include a `Store` entity.

Products belong directly to vendors.

---

# User

`User` represents the shared platform identity.

A user may have one or more roles.

```text
User
├── Customer
├── Vendor
└── Admin
```

Role-specific information is stored separately.

---

# Customer

The customer represents commerce-specific customer information.

A customer may have:

```text
Customer
├── Addresses
├── Carts
├── Orders
└── Reviews
```

---

# Vendor

A vendor represents the business entity responsible for products.

```text
Vendor
├── Products
└── Storefront (0..1)
```

A vendor may own:

* zero storefronts
* exactly one storefront

The current domain intentionally does not support multiple storefronts per vendor.

---

# Product

A product belongs directly to a vendor.

```text
Vendor
    └── Products
```

A product includes information such as:

* name
* description
* price
* stock
* status
* visibility
* timestamps

Products may be soft deleted.

Soft-deleted products must not be shown to customers.

Paused products are also unavailable for customer purchase.

---

# Product Visibility

Products can be available through one or more customer-facing channels.

The current business states are:

```text
MARKETPLACE_ONLY
STOREFRONT_ONLY
BOTH
HIDDEN
```

The exact schema representation may evolve.

The business behavior is fixed.

---

# Storefront

A storefront is an optional vendor-owned commerce channel.

```text
Vendor 1 ─── 0..1 Storefront
```

A storefront:

* belongs to one vendor
* presents products belonging to that vendor
* has its own shopping context
* uses the shared platform identity
* uses a vendor-specific subdomain in the POC

The exact customization and implementation model remains undecided.

The current domain model intentionally does not assume:

* themes
* page builders
* layout engines
* arbitrary templates

Those will be introduced only when the storefront product direction is designed.

---

# Cart

A cart belongs to a customer and represents a shopping context.

```text
Cart
├── customerId
├── source
├── storefrontId?
└── CartItems
```

The cart source is conceptually:

```text
MARKETPLACE
STOREFRONT
```

Business invariants:

### Marketplace cart

```text
source = MARKETPLACE
storefrontId = null
```

A customer can have one active marketplace cart.

The cart may contain products from multiple vendors.

---

### Storefront cart

```text
source = STOREFRONT
storefrontId = required
```

A customer can have one active cart per storefront.

Conceptually:

```text
Customer
├── Marketplace Cart
├── Storefront A Cart
└── Storefront B Cart
```

These carts are independent.

---

# CartItem

A cart item represents a product selected within a cart.

Conceptually:

```text
Cart
    └── CartItems
            └── Product
```

The cart should not be treated as a permanent historical record.

Historical purchase data belongs to the order.

---

# Address

Addresses belong to the customer.

A customer may maintain multiple addresses.

Orders snapshot the required shipping information rather than depending exclusively on mutable customer addresses.

This prevents historical orders from changing when a customer later updates an address.

---

# Order

An order represents a completed checkout.

```text
Order
├── Customer
├── Source
├── Storefront?
├── Shipping Snapshot
└── OrderItems
```

An order does not directly belong to a single vendor.

This is important because marketplace orders may contain products from multiple vendors.

Therefore:

```text
Order.vendorId
```

is not part of the model.

---

# OrderItem

Order items represent the purchased products.

Each order item contains the vendor relationship required for vendor-specific operations.

Conceptually:

```text
OrderItem
├── Order
├── Product reference
├── Vendor reference
├── Product snapshot
├── Quantity
├── Unit price snapshot
└── Line total
```

Relevant product information is snapshotted to preserve historical accuracy.

Stock itself is not snapshotted as part of the product data.

Stock is reduced according to the ordered quantity during checkout.

---

# Order Sources

Orders are created from one of two contexts.

## Marketplace

```text
Order
├── source = MARKETPLACE
└── OrderItems
      ├── Vendor A Product
      ├── Vendor B Product
      └── Vendor C Product
```

The customer sees one parent order.

---

## Storefront

```text
Order
├── source = STOREFRONT
├── storefrontId
└── OrderItems
      └── Products belonging to the storefront's vendor
```

---

# Reviews

Reviews are tied to actual purchases.

A customer may review the same product multiple times across different orders.

However, an individual order item may only receive one review.

Conceptually:

```text
Customer
    ↓
OrderItem
    ↓
Review
```

This prevents repeated reviews for the same purchased item while allowing legitimate repeat purchases to generate additional reviews.

---

# Domain Principles

## Direct ownership

```text
Vendor → Product
```

not:

```text
Vendor → Store → Product
```

---

## Context-aware commerce

Carts and orders understand where the shopping interaction originated.

```text
MARKETPLACE
STOREFRONT
```

---

## Historical integrity

Orders snapshot information that must remain historically accurate.

Customer profile or product changes must not rewrite completed order history.

---

## No premature entities

Entities are introduced only when they have meaningful responsibilities.

The current model intentionally excludes:

* Store
* VendorOrder
* Inventory
* Theme
* Storefront Template
* Page Builder

These may be introduced later if concrete requirements justify them.