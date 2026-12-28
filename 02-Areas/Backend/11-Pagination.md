---
title: 11-Pagination
tags: [backend/api]
---
## Purpose

Pagination limits how much data is returned at once.

Instead of:

```txt
Return 10,000 users
```

Return:

```txt
10 users at a time
```

---

## Why?

Without pagination:

```txt
Request
↓
Load everything
↓
Large response
↓
Slow API
```

With pagination:

```txt
Request
↓
Load small chunk
↓
Fast response
```

---

## Core Idea

Client requests a page.

Example:

```txt
?page=2&limit=10
```

Meaning:

```txt
Page 2
10 records per page
```

---

## Terms

|Term|Meaning|
|---|---|
|page|Current page|
|limit|Records per page|
|total|Total records|
|skip|Records to ignore|

---

## Skip Formula

```txt
skip = (page - 1) × limit
```

Examples:

|Page|Limit|Skip|
|---|---|---|
|1|10|0|
|2|10|10|
|3|10|20|

---

## Database Query

Prisma uses:

```ts
await prisma.user.findMany({
  skip: 10,
  take: 10,
});
```

Meaning:

```txt
Skip first 10 records
Return next 10 records
```

Example:

```txt
Records 1-10
↓
Page 1

Records 11-20
↓
Page 2
```

---

## Typical Flow

```mermaid
flowchart LR
    A["Request"]
    B["Read Page & Limit"]
    C["Validate"]
    D["Calculate Skip"]
    E["Database Query"]
    F["Results"]

    A --> B --> C --> D --> E --> F
```

---

## Total Count

Pagination usually requires the total number of records.

Example:

```txt
Page: 2
Limit: 10
Total: 57
```

Now the frontend can calculate:

```txt
Total Pages = 6
```

Prisma:

```ts
const total =
  await prisma.user.count();
```

---

## Common Response Shape

```json
{
  "data": [...],
  "pagination": {
    "page": 2,
    "limit": 10,
    "total": 57
  }
}
```

---

## Validation

Validate:

```txt
page >= 1
limit >= 1
```

Prevent:

```txt
?page=-10

?limit=0

?limit=1000000
```

---

## Common Defaults

If not provided:

```txt
page = 1
limit = 10
```

Example:

```ts
const page =
  Number(searchParams.get("page")) || 1;

const limit =
  Number(searchParams.get("limit")) || 10;
```

---

## Important Rules

### Always Limit Results

Bad:

```txt
GET /users
↓
Return everything
```

Good:

```txt
GET /users?page=1&limit=10
```

### Validate Limit

Users should not be able to request:

```txt
1,000,000 rows
```

Set a maximum.

Example:

```txt
max limit = 100
```