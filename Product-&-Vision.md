# 2. Product & Vision

# Product & Vision

## The Problem

Building a marketplace and building a vendor storefront are often treated as two separate products.

A traditional marketplace focuses on shared discovery:

```text
Customer
    ↓
Marketplace
    ↓
Products from multiple vendors
```

A storefront platform focuses on helping individual businesses create their own commerce presence:

```text
Customer
    ↓
Brand / Storefront
    ↓
Products from one business
```

This project explores a model that supports both experiences on top of a shared platform foundation.

The goal is not to build a clone of an existing marketplace or storefront platform.

The goal is to design a commerce platform where vendors can participate in a shared marketplace while also having the ability to operate an independent storefront.

---

## Product Direction

The platform consists of two commerce channels.

### Shared Marketplace

The marketplace is the shared discovery and commerce environment.

Customers can:

* browse products from multiple vendors
* search and filter products
* add products from different vendors to the same marketplace cart
* complete a single checkout
* view a single parent order containing the purchased items

The marketplace is product-centric.

Customers are not required to understand the internal vendor structure to complete a purchase.

---

### Independent Vendor Storefront

A vendor may optionally operate one independent storefront.

The storefront is associated directly with the vendor.

```text
Vendor
    └── Storefront (optional)
```

The storefront contains products belonging to that vendor.

It represents an additional customer-facing channel rather than a separate vendor identity.

For the POC, storefronts are expected to use vendor-specific subdomains.

Conceptually:

```text
vendor-name.platform-domain.com
```

Support for custom domains is future scope.

The exact storefront implementation model, including layout customization, themes, templates, and vendor-specific branding controls, is intentionally not yet defined.

The platform should remain extensible toward those capabilities without prematurely building a storefront engine.

---

## Shared Product Foundation

Marketplace and storefront experiences are built around the same underlying platform identity.

A customer does not need separate accounts for:

* the marketplace
* Vendor A's storefront
* Vendor B's storefront
* Vendor C's storefront

The same authenticated identity is recognized across the platform.

Conceptually:

```text
                    Platform Identity
                           │
          ┌────────────────┼────────────────┐
          │                │                │
     Marketplace      Storefront A      Storefront B
```

Authentication is platform-level.

The current shopping context determines which cart and commerce flow the customer is interacting with.

---

## Product Visibility

A vendor controls where a product is available.

A product can be:

```text
MARKETPLACE_ONLY
STOREFRONT_ONLY
BOTH
HIDDEN
```

This allows marketplace participation and storefront presentation to evolve independently.

For example:

```text
Product A
→ Marketplace only

Product B
→ Vendor storefront only

Product C
→ Marketplace + storefront

Product D
→ Hidden
```

The exact persistence representation will be decided during schema design.

The business behavior is what is currently fixed.

---

## Core Product Principles

### One platform, multiple commerce channels

The marketplace and storefront are not separate products with separate user systems.

They are different customer-facing channels built on the same platform.

---

### Vendor-centric ownership

Products belong directly to vendors.

```text
Vendor
    └── Products
```

The platform does not introduce an intermediate `Store` entity in the POC.

A business entity should exist only when it has meaningful responsibilities, lifecycle, and rules.

The previous `Vendor → Store → Product` model introduced an unnecessary layer for the current product direction.

---

### Shared identity

A user can interact with multiple areas of the platform using one identity.

This includes:

* customer experiences
* vendor capabilities
* administrative capabilities
* marketplace
* vendor storefronts

Authorization determines what the user is allowed to do.

---

### Marketplace simplicity

A marketplace customer should see a straightforward commerce flow:

```text
Discover
    ↓
Add to Cart
    ↓
Checkout
    ↓
Order
```

A customer should not be forced to understand internal vendor order segmentation.

A marketplace checkout creates one parent order containing the relevant order items.

---

### Extensibility without premature abstraction

The product intentionally leaves room for future storefront capabilities.

However, the POC will not prematurely build:

* a page builder
* a storefront engine
* a theme marketplace
* arbitrary layout configuration
* visual drag-and-drop editing
* custom domain infrastructure

Those capabilities will only be designed when there is a concrete product direction for them.

---

## Long-Term Vision

The long-term direction is a commerce platform with:

```text
                     Platform
                         │
          ┌──────────────┴──────────────┐
          │                             │
      Marketplace                  Vendor Commerce
                                        │
                                   Storefront
```

Potential future evolution includes:

* vendor-specific branding
* storefront templates
* layout variations
* custom domains
* more advanced product presentation controls
* richer analytics
* inventory management
* fulfillment workflows
* payment integrations
* additional commerce channels

The POC is not attempting to build all of this.

Its purpose is to establish the core product and engineering foundation correctly enough that future capabilities can evolve from it.