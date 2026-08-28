## Overview

The platform uses one shared identity system.

A user represents a person interacting with the platform.

Role-specific information is stored separately from the core user identity.

Conceptually:

```text
User
├── Customer
├── Vendor
└── Admin
```

A single user may hold multiple roles.

For example:

```text
User
├── CUSTOMER
└── VENDOR
```

or:

```text
User
├── CUSTOMER
└── ADMIN
```

---

# Core User

The `User` entity represents shared identity information.

Examples include:

* authentication identity
* email
* name
* account status
* timestamps

The `User` entity should not become a dumping ground for role-specific business data.

---

# Roles

Roles are represented independently from role-specific profile data.

The platform supports:

```text
CUSTOMER
VENDOR
ADMIN
```

A user may have multiple roles simultaneously.

The recommended relationship is:

```text
User
    │
    └── UserRoles
            ├── CUSTOMER
            ├── VENDOR
            └── ADMIN
```

This provides explicit role relationships and avoids coupling role assignment to a fixed database array implementation.

The exact database schema will be finalized during implementation.

---

# Customer

Every normal platform user begins with customer capabilities.

Customer-specific information is stored separately.

```text
User
    └── Customer Profile
```

Customer responsibilities include:

* addresses
* carts
* orders
* reviews

---

# Vendor

A vendor represents the commerce identity responsible for products.

```text
User
    │
    └── Vendor Profile
            ├── Products
            └── Storefront (optional)
```

A user becomes associated with vendor capabilities through an onboarding or administrative workflow.

The vendor is not represented as a separate authentication identity.

---

# Admin

Administrative capabilities are also role-based.

An administrator has:

```text
User
+
ADMIN role
+
Admin-specific profile or metadata when required
```

Administrative privileges must not be inferred from frontend routes.

Authorization is enforced at the API and business-operation level.

---

# Shared Identity Across Channels

Authentication is platform-wide.

The same identity works across:

```text
Marketplace
Vendor Dashboard
Admin Dashboard
Vendor Storefronts
```

A customer visiting multiple storefronts should not need to create a new account for each storefront.

Conceptually:

```text
                  User Identity
                       │
       ┌───────────────┼────────────────┐
       │               │                │
 Marketplace       Storefront A      Storefront B
```

Authentication identifies the user.

Authorization determines what the user can do.

---

# Role Assignment Principles

The platform does not require users to create separate accounts for every role.

Examples:

```text
Customer signs up
        ↓
CUSTOMER role
```

Later:

```text
Admin onboards customer as vendor
        ↓
CUSTOMER + VENDOR
```

Or:

```text
Admin grants administrative access
        ↓
CUSTOMER + ADMIN
```

The user remains one identity throughout the platform.