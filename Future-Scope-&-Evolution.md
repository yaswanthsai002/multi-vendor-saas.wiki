# Future Scope & Evolution

## Overview

The POC intentionally focuses on building a coherent and working multi-vendor commerce system.

The following capabilities are not rejected. They are deliberately postponed.

They should be introduced only after the existing system provides a stable foundation or when a real product requirement justifies them.

---

# Product Evolution

## Product Variants

Products may later support variants.

For example:

```text
T-Shirt
│
├── Small
├── Medium
├── Large
│
├── Red
├── Blue
└── Black
```

Each variant may eventually have:

* Independent price.
* Independent stock.
* SKU.
* Variant-specific media.

Variants and configurable product combinations are outside the POC.

---

# Inventory Management

Stock currently exists directly on `Product`.

Future inventory management may introduce:

```text
Product
   │
   ▼
Inventory
   │
   ├── Stock movements
   ├── Reservations
   ├── Warehouses
   └── Availability tracking
```

This would support more advanced commerce requirements.

---

# Multi-Store Vendor Experience

The schema supports multiple stores per vendor.

The POC UI restricts vendors to one store.

Future development may allow vendors to:

* Create multiple stores.
* Manage separate storefronts.
* Operate different brands.
* Operate stores across locations.
* Manage different product catalogs.

---

# Dedicated Storefront Domains

Vendors may later receive dedicated storefront experiences.

Possible forms include:

```text
vendor-a.platform.com
```

or:

```text
vendor-domain.com
```

The platform may support both:

* Marketplace discovery.
* Dedicated branded storefronts.

The initial POC keeps the implementation simpler while preserving this product direction.

---

# Vendor Organizations

The current POC assumes a simple relationship between a user and vendor.

Future vendor organizations may support multiple users.

```text
Vendor
│
├── Owner
├── Store Manager
├── Product Manager
└── Order Manager
```

This would introduce:

```text
User
   │
   ▼
VendorMembership
   │
   ▼
Vendor
```

---

# RBAC and Permissions

The current POC uses broad roles:

```text
CUSTOMER
VENDOR
ADMIN
```

Future authorization may introduce:

```text
Roles
   │
   ▼
Permissions
```

Potential capabilities include:

```text
products:create
products:update
products:delete

orders:view
orders:update

inventory:manage

store:manage
```

Custom roles and permissions may eventually be supported.

---

# Vendor Applications

The current POC allows administrators to onboard vendors.

A future workflow may allow customers to apply to become vendors.

For example:

```text
Customer
   │
   ▼
Vendor Application
   │
   ▼
Admin Review
   │
   ├── Approved
   └── Rejected
```

Approval would grant the appropriate vendor capability.

---

# Authentication

The POC supports:

* Email and password.
* Google Sign-In.

Future authentication options may include:

* Microsoft.
* GitHub.
* Other OAuth providers.
* Enterprise identity providers.

These should only be added when they provide actual product value.

---

# Payments

Payments are intentionally excluded from the POC.

Future payment support may introduce:

```text
Checkout
   │
   ▼
Payment Provider
   │
   ├── Payment
   ├── Refund
   └── Payment Status
```

Payment integration introduces additional concerns such as:

* Payment confirmation.
* Webhooks.
* Refunds.
* Failed payments.
* Idempotency.
* Reconciliation.

These are intentionally deferred.

---

# Seller Payouts

The POC does not manage vendor payouts.

Future functionality may include:

* Vendor balances.
* Platform fees.
* Commission calculation.
* Payout schedules.
* Payment reconciliation.

This becomes relevant only after payment processing exists.

---

# Promotions

Future commerce features may include:

* Coupons.
* Discounts.
* Vendor promotions.
* Platform-wide promotions.
* Promotional pricing.

These are intentionally excluded to keep initial checkout logic manageable.

---

# Notifications

The POC introduces SSE for selected real-time updates.

A broader notification system may later include:

* Email notifications.
* In-app notifications.
* Push notifications.
* Notification preferences.
* Notification history.

---

# Analytics

The POC does not include advanced analytics.

Future analytics may provide:

### Vendors

* Sales performance.
* Product performance.
* Inventory insights.
* Order trends.

### Platform

* Vendor activity.
* Customer behavior.
* Platform growth.
* Marketplace performance.

Analytics should be driven by real product requirements rather than added as dashboard decoration.

---

# Search and Discovery

The initial product browsing experience can later evolve toward:

* Advanced filtering.
* Full-text search.
* Search indexing.
* Product ranking.
* Personalized discovery.
* Recommendations.

Recommendations are intentionally outside the initial POC.

---

# Scaling & Infrastructure

The initial architecture does not introduce distributed infrastructure.

Future scaling may include:

```text
CDN
│
Load Balancer
│
API Instances
│
Caching
│
Background Workers
│
Message Queue
│
Event Processing
```

Potential technologies and infrastructure should be chosen based on actual bottlenecks rather than assumptions.