---
title: 13-Sorting
tags: [backend/api]
---
## Purpose

Sorting controls the order of returned records.

Instead of:

```txt
Random-looking order
```

Return:

```txt
Newest first
```

or

```txt
Oldest first
```

---

## Core Idea

Client specifies:

```txt
What field?
What order?
```

Example:

```txt
?sort=createdAt&order=desc
```

Meaning:

```txt
Sort by creation date
Newest first
```

---

## Common Sort Fields

|Field|Meaning|
|---|---|
|createdAt|Creation date|
|updatedAt|Last update date|
|name|Alphabetical order|
|email|Email order|

---

## Sort Order

### Ascending

```txt
asc
```

Example:

```txt
1
2
3
4
5
```

Oldest first.

Alphabetically:

```txt
Alice
Bob
John
```

---

### Descending

```txt
desc
```

Example:

```txt
5
4
3
2
1
```

Newest first.

Alphabetically:

```txt
John
Bob
Alice
```

---

## Database Query

Prisma:

```ts
await prisma.user.findMany({
  orderBy: {
    createdAt: "desc",
  },
});
```

Meaning:

```txt
Sort by createdAt
Newest users first
```

---

## Sorting By Name

Prisma:

```ts
await prisma.user.findMany({
  orderBy: {
    name: "asc",
  },
});
```

Result:

```txt
Alice
Bob
John
```

---

## Combining With Filtering

Request:

```txt
?role=ADMIN&sort=createdAt&order=desc
```

Example:

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
  },
  orderBy: {
    createdAt: "desc",
  },
});
```

Filtering decides:

```txt
Which records?
```

Sorting decides:

```txt
In what order?
```

---

## Combining With Pagination

Request:

```txt
?page=2&limit=10&sort=createdAt&order=desc
```

A common query:

```ts
await prisma.user.findMany({
  orderBy: {
    createdAt: "desc",
  },
  skip: 10,
  take: 10,
});
```

Typical processing order:

```txt
Filter
↓
Sort
↓
Paginate
```

---

## Validation

Validate allowed sort fields.

Allowed:

```txt
createdAt
updatedAt
name
```

Reject:

```txt
?sort=passwordHash
```

or

```txt
?sort=randomField
```

---

Validate order.

Allowed:

```txt
asc
desc
```

Reject:

```txt
?order=sideways
```

---

## Important Rules

### Never Trust Sort Fields

Bad:

```txt
Any field can be sorted
```

Good:

```txt
Only allow known fields
```

Example:

```ts
const allowedSortFields = [
  "createdAt",
  "updatedAt",
  "name",
];
```

---

### Sorting Should Be Optional

Default example:

```txt
createdAt desc
```

when no sort options are provided.

---

### Keep Sorting In Database

Bad:

```txt
Get everything
↓
Sort in code
```

Good:

```txt
Sort in database query
↓
Return sorted results
```

This reduces memory usage and data transfer.

---

## Sorting Lifecycle

```mermaid
flowchart LR
    A["Request"]
    B["Read Sort Options"]
    C["Validate"]
    D["Build Query"]
    E["Database"]
    F["Sorted Results"]

    A --> B --> C --> D --> E --> F
```