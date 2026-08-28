# Authentication & Authorization

## Overview

Authentication and authorization are separate concerns.

Authentication answers:

> Who is this user?

Authorization answers:

> What is this user allowed to do?

The current POC keeps authentication relatively simple while ensuring the identity model can evolve later.

The supported authentication methods are:

* Email and password
* Google Sign-In

Additional authentication providers are intentionally outside the current scope.

---

# Platform Identity

Each person has one platform identity represented by `User`.

A user should not need separate accounts for different roles.

For example, the same person may:

* Purchase products as a customer.
* Operate a vendor business.
* Perform administrative actions.

Conceptually:

```text
User
├── CUSTOMER
├── VENDOR
└── ADMIN
```

Roles represent responsibilities within the platform. They do not represent separate accounts.

---

# Email and Password Authentication

Users can create an account using:

```text
Email
+
Password
```

Passwords must never be stored directly.

Only a secure password hash is stored.

The basic authentication flow is:

```text
User
  │
  ▼
Email + Password
  │
  ▼
Backend
  │
  ├── Find User by Email
  │
  ├── Verify Password
  │
  └── Create Authenticated Session
```

The exact session/token implementation will be finalized during implementation.

---

# Google Sign-In

Users can also authenticate using Google.

The frontend obtains an identity credential from Google and sends it to the backend.

The backend must verify the identity before trusting it.

Conceptually:

```text
User
  │
  ▼
Google Sign-In
  │
  ▼
Google Identity Credential
  │
  ▼
Backend
  │
  ├── Verify credential
  ├── Verify issuer
  ├── Verify audience/client
  ├── Validate identity claims
  │
  ▼
Find or Create User
  │
  ▼
Create Authenticated Session
```

The backend must not trust user identity information sent directly from the client without verification.

---

# Account Linking

The platform should treat the same verified email identity as the same user where appropriate.

For example:

```text
Day 1
Email + Password
yaswanth@example.com
        │
        ▼
User #123
```

Later:

```text
Day 2
Google Sign-In
yaswanth@example.com
        │
        ▼
User #123
```

The user should not automatically receive a second platform account merely because they used a different sign-in method.

The exact account-linking and verification rules will be finalized during implementation, especially around email verification and provider trust.

---

# AuthenticationAccount

The current direction supports a separate `AuthenticationAccount` model if multiple authentication identities need to be associated with one `User`.

Conceptually:

```text
User
│
├── Email + Password
│
└── Google
```

This model keeps authentication methods separate from the core platform identity.

However, the exact schema is an implementation decision.

The important principle is:

> Authentication methods may evolve, but the platform identity remains a single `User`.

The POC supports only:

```text
EMAIL_PASSWORD
GOOGLE
```

The architecture should not assume that only these two methods can ever exist.

---

# Authorization

The current POC uses role-based authorization.

Supported roles are:

```text
CUSTOMER
VENDOR
ADMIN
```

A user may hold multiple roles.

Authorization checks determine whether an authenticated user can perform a particular operation.

Examples:

```text
CUSTOMER
→ Browse products
→ Manage cart
→ Checkout
→ View personal orders
→ Review eligible purchases
```

```text
VENDOR
→ Manage own vendor data
→ Manage stores
→ Manage products
→ Manage vendor orders
```

```text
ADMIN
→ Manage vendors
→ Perform platform administration
```

Authorization should not rely only on frontend UI restrictions.

The backend must enforce authorization.

---

# Ownership Checks

Roles alone are not sufficient.

For example:

```text
User has VENDOR role
```

does not mean:

```text
User can modify every vendor's product
```

The backend must verify ownership or domain access.

Conceptually:

```text
Authenticated User
        │
        ▼
Has required role?
        │
        ▼
Owns / has access to resource?
        │
        ▼
Allow or Reject
```

This principle applies to resources such as:

* Stores
* Products
* Vendor orders
* Customer orders
* Reviews
* Addresses

---

# Current POC Authorization Model

The POC intentionally uses a simple model.

```text
User
└── Roles
    ├── CUSTOMER
    ├── VENDOR
    └── ADMIN
```

Fine-grained permissions are not implemented yet.

For example, the POC does not distinguish:

```text
Vendor Owner
Store Manager
Inventory Manager
Order Manager
Support Agent
```

Those capabilities require a more complete authorization architecture.

---

# Future Authorization Evolution

The current model can later evolve toward:

```text
User
   │
   ▼
VendorMembership
   │
   ├── Vendor
   │
   └── Role
          │
          ▼
      Permissions
```

This would allow multiple users to participate in a vendor organization with different responsibilities.

Potential future permissions could include:

```text
products:create
products:update
products:delete

orders:view
orders:update

inventory:manage

store:manage
```

This is intentionally outside the POC.

The current role model should not be prematurely replaced with a complex RBAC system before there is a real requirement for it.

---

# Security Principles

The authentication and authorization system should follow these principles:

* Passwords are never stored in plain text.
* Authentication credentials are verified by the backend.
* Google identity information is validated before use.
* Authorization is enforced on the backend.
* Roles do not automatically imply ownership of every resource.
* Sensitive operations require both authentication and appropriate authorization.
* A single person should not need duplicate platform accounts for different responsibilities.

---

# Current Scope

The POC includes:

* User registration.
* Email and password authentication.
* Google Sign-In.
* Multiple roles per user.
* Role-based backend authorization.
* Resource ownership checks.

The following are intentionally deferred:

* Additional OAuth providers.
* Fine-grained permissions.
* Custom roles.
* Vendor memberships.
* Multi-user vendor organizations.
* Enterprise identity providers.
* Advanced account recovery flows.

## Shared Platform Identity

Authentication is platform-wide.

A single authenticated identity is recognized across:

* the marketplace
* customer account areas
* vendor areas
* administrative areas
* vendor storefronts

A customer does not need to create a separate account for every vendor storefront.

Conceptually:

```text
                    Platform Identity
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
    Marketplace       Storefront A       Storefront B
```

Authentication determines who the user is.

Authorization determines what the user is allowed to do.

The current shopping context must not create a separate identity system.