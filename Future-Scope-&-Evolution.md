## Purpose

The current POC establishes the core product and engineering foundation.

This page documents capabilities intentionally deferred beyond the immediate implementation.

Deferred capabilities are not automatically planned features.

They should be revisited only when the product direction and requirements justify them.

---

# Storefront Evolution

The current model establishes:

```text
Vendor
    └── Storefront (0..1)
```

The detailed storefront experience is intentionally not yet defined.

Potential future capabilities include:

* vendor-specific branding
* storefront themes
* layout variations
* reusable storefront templates
* configurable product presentation
* custom navigation
* custom landing pages
* richer content sections
* storefront-specific design controls

The POC does not build a page builder or configurable storefront engine.

Those abstractions should only be introduced after the product has a concrete requirement for them.

---

# Custom Domains

The POC uses vendor-specific subdomains.

Conceptually:

```text
vendor-name.platform-domain.com
```

A future evolution may support:

```text
vendorbrand.com
```

Custom domain support introduces additional concerns such as:

* domain verification
* DNS configuration
* SSL certificates
* routing
* domain ownership
* security boundaries

These concerns are intentionally outside the current POC.

---

# Inventory

The POC stores stock directly on products.

Future inventory capabilities may include:

* inventory locations
* warehouses
* stock reservations
* stock movements
* inventory history
* low-stock notifications
* multi-location inventory

A dedicated inventory domain should not be introduced until stock management requires responsibilities beyond a simple product quantity.

---

# Payments

The POC does not integrate a real payment provider.

Future work may include:

* payment intents
* payment confirmation
* payment failures
* refunds
* webhook processing
* reconciliation
* provider abstraction

Payment architecture should be designed around the selected provider and actual business requirements.

---

# Shipping and Fulfillment

Future capabilities may include:

* shipping methods
* shipping rates
* fulfillment workflows
* tracking
* partial fulfillment
* returns
* delivery status

These are intentionally outside the initial order model.

---

# Promotions and Discounts

Potential future features include:

* coupon codes
* percentage discounts
* fixed discounts
* product-specific promotions
* vendor promotions
* marketplace-wide campaigns

A promotion engine is intentionally excluded from the POC because pricing rules can quickly become a separate domain.

---

# Search

The POC may begin with database-backed search and filtering.

Future evolution may include:

* dedicated search infrastructure
* full-text search
* ranking
* autocomplete
* typo tolerance
* facets
* recommendations

Search infrastructure should only be introduced when the product scale or search requirements justify it.

---

# Analytics

Potential future analytics include:

### Vendor

* product performance
* sales performance
* conversion metrics
* customer behavior

### Platform

* marketplace performance
* vendor activity
* product performance
* operational metrics

Analytics is intentionally outside the core transaction flow.

---

# Multi-Region and Multi-Currency

Potential future capabilities:

* multiple currencies
* region-specific pricing
* localization
* regional tax rules
* region-specific catalogs

These capabilities introduce significant domain complexity and are not part of the POC.

---

# Additional Commerce Channels

The current product has two conceptual customer-facing channels:

```text
Marketplace
Storefront
```

Future requirements may introduce additional channels or integrations.

The current domain should remain adaptable without prematurely creating a generic channel framework.

A generic abstraction should only be introduced when at least two or more real implementations require the same behavior.

---

# Architecture Evolution

The project should evolve based on actual requirements.

Future changes may include:

* background job processing
* caching
* search infrastructure
* object storage
* CDN integration
* event-driven workflows
* observability
* horizontal scaling

These are not immediate requirements.

The POC should first establish correct boundaries and complete core flows before introducing infrastructure complexity.

---

## Final rule

The purpose of this project is not to predict every future feature.

The purpose is to build a coherent foundation that can evolve when future requirements become real.

Avoid adding:

* entities
* services
* abstractions
* infrastructure
* configuration systems

solely because they might be useful someday.