---
title: 12-Filtering
tags: [backend/api]
---
## Purpose

Filtering returns only the records that match certain conditions.

Instead of:

```txt
All Users
```

Return:

```txt
Only Admins
```

or

```txt
Only Members of Team 5
```

---

## Core Idea

Client provides filter values.

Example:

```txt
?role=ADMIN
```

Meaning:

```txt
Only return admins
```

---

## Common Filters

|  |  |
| --- | --- |
|  |  |
|  |  |
|  |  |
|  |  |

---

## Single Filter

Request:

```txt
/users?role=ADMIN
```

Flow:

```txt
Read role
↓
Build query
↓
Return matching users
```

Prisma:

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
  },
});
```

---

## Multiple Filters

Request:

```txt
/users?role=ADMIN&status=ACTIVE
```

Meaning:

```txt
Role = ADMIN
AND
Status = ACTIVE
```

Prisma:

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
    status: "ACTIVE",
  },
});
```

Only records matching both conditions are returned.

---

## Optional Filters

Sometimes filters are not provided.

Request:

```txt
/users
```

Meaning:

```txt
Return all users
```

Request:

```txt
/users?role=ADMIN
```

Meaning:

```txt
Apply role filter
```

Build filters only when values exist.

Example:

```ts
const where: Prisma.UserWhereInput = {};

if (role) {
  where.role = role;
}
```

---

## Search Filter

Request:

```txt
/users?search=john
```

Meaning:

```txt
Find users matching "john"
```

Prisma:

```ts
await prisma.user.findMany({
  where: {
    name: {
      contains: "john",
      mode: "insensitive",
    },
  },
});
```

---

## Combining Filters

Request:

```txt
/users?role=ADMIN&search=john
```

Flow:

```txt
Read Filters
↓
Build Query
↓
Return Matches
```

Example:

```ts
const where: Prisma.UserWhereInput = {
  role: "ADMIN",
  name: {
    contains: "john",
    mode: "insensitive",
  },
};
```

---

## Combining With Pagination

Request:

```txt
/users?role=ADMIN&page=2&limit=10
```

Filtering decides:

```txt
Which records?
```

Pagination decides:

```txt
How many records?
```

Example:

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
  },
  skip: 10,
  take: 10,
});
```

---

## Validation

Validate filter values before using them.

Example:

```txt
role must be:
OWNER
ADMIN
MEMBER
```

Reject:

```txt
?role=SUPER_ADMIN
```

if that role does not exist.

Example:

```ts
const result = schema.safeParse({
  role,
});
```

---

## Important Rules

### Filters Should Be Optional

Bad:

```txt
Always require role
```

Good:

```txt
Apply role filter only if present
```

---

### Validate Before Querying

```txt
Read Filters
↓
Validate
↓
Build Query
↓
Database
```

---

### Keep Filtering In Database

Bad:

```txt
Get all users
↓
Filter in code
```

Good:

```txt
Filter in database query
↓
Return only matches
```

Less data transferred and less work performed.

---

## Filtering Lifecycle

```mermaid
flowchart LR
    A["Request"]
    B["Read Filters"]
    C["Validate"]
    D["Build Query"]
    E["Database"]
    F["Results"]

    A --> B --> C --> D --> E --> F
```