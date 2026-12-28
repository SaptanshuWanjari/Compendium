---
title: 08-Prisma-CRUD
tags: [backend/database/prisma]
---
## What is Prisma?

Prisma is the tool we use to talk to the database.

Without Prisma:

```mermaid
flowchart LR
    A["Route Handler"]
    B["Raw SQL"]
    C["Database"]

    A --> B --> C
```

With Prisma:

```mermaid
flowchart LR
    A["Route Handler"]
    B["Prisma"]
    C["Database"]

    A --> B --> C
```

Prisma makes database operations easier to read and write.

---

## Prisma Client

We create a Prisma client:

```ts
const prisma = new PrismaClient();
```

Usually shared through:

```txt
lib/prisma.ts
```

So the whole app uses one client.

```mermaid
flowchart LR
    A["Route 1"]
    B["Route 2"]
    C["Route 3"]

    D["Prisma Client"]

    A --> D
    B --> D
    C --> D
```

---

# Create

## Creating a User

```ts
const user = await prisma.user.create({
  data: {
    name: "John",
    email: "john@test.com",
  },
});
```

Flow:

```mermaid
flowchart LR
    A["Request"]
    B["Validate"]
    C["Create User"]
    D["Database"]
    E["Response"]

    A --> B --> C --> D --> E
```

---

## What Gets Stored?

Input:

```txt
name = John
email = john@test.com
```

Database:

|id|name|email|
|---|---|---|
|1|John|[john@test.com](mailto:john@test.com)|

Prisma returns the created row.

```mermaid
flowchart LR
    A["Input Data"]
    B["Prisma Create"]
    C["Database Row"]
    D["Created User"]

    A --> B --> C --> D
```

---

# Read

## Find All Users

```ts
const users =
  await prisma.user.findMany();
```

Result:

```txt
[
  User,
  User,
  User
]
```

```mermaid
flowchart LR
    A["findMany()"]
    B["Database"]
    C["All Users"]

    A --> B --> C
```

---

## Find One User

```ts
const user =
  await prisma.user.findUnique({
    where: {
      id: 1,
    },
  });
```

Flow:

```mermaid
flowchart LR
    A["id"]
    B["Database Lookup"]
    C["User"]

    A --> B --> C
```

---

## Not Found

Prisma returns:

```ts
null
```

when no record exists.

Example:

```txt
GET /users/999
```

```mermaid
flowchart LR
    A["User ID"]
    B["Database"]
    C{"Found?"}

    A --> B --> C
    C -->|No| D["null"]
    C -->|Yes| E["User"]
```

Then return:

```txt
404 Not Found
```

---

# Update

## Update User

```ts
const user =
  await prisma.user.update({
    where: {
      id: 1,
    },
    data: {
      name: "Updated Name",
    },
  });
```

Flow:

```mermaid
flowchart LR
    A["Find User"]
    B["Update Values"]
    C["Save"]

    A --> B --> C
```

---

## Partial Updates

You only send fields that change.

Example:

```ts
data: {
  name: "John"
}
```

Email remains unchanged.

```mermaid
flowchart LR
    A["Current User"]
    B["Update Name"]
    C["Email Unchanged"]

    A --> B
    A --> C
```

---

# Delete

## Delete User

```ts
const user =
  await prisma.user.delete({
    where: {
      id: 1,
    },
  });
```

Flow:

```mermaid
flowchart LR
    A["Find User"]
    B["Delete Row"]
    C["Response"]

    A --> B --> C
```

---

# Filtering

## Get Admin Users

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
  },
});
```

Meaning:

```txt
Only return admins
```

```mermaid
flowchart LR
    A["All Users"]
    B["role = ADMIN"]
    C["Admins Only"]

    A --> B --> C
```

---

## Multiple Conditions

```ts
await prisma.user.findMany({
  where: {
    role: "ADMIN",
    active: true,
  },
});
```

Meaning:

```txt
Must be ADMIN
AND
Must be active
```

```mermaid
flowchart LR
    A["Users"]
    B["ADMIN"]
    C["ACTIVE"]
    D["Results"]

    A --> B --> C --> D
```

---

# Pagination
---

## Skip

```ts
skip: 10
```

Meaning:

```txt
Ignore first 10 rows
```

---

## Take

```ts
take: 10
```

Meaning:

```txt
Return 10 rows
```

---

## Example

```ts
await prisma.user.findMany({
  skip: 10,
  take: 10,
});
```

Flow:

```mermaid
flowchart LR
    A["Rows 1-10"]
    B["Skipped"]
    C["Rows 11-20"]
    D["Returned"]

    A --> B
    C --> D
```

---

## Pagination Formula

For page-based pagination:

```txt
skip = (page - 1) × limit
```

Example:

|Page|Limit|Skip|
|---|---|---|
|1|10|0|
|2|10|10|
|3|10|20|

```mermaid
flowchart LR
    A["Page"]
    B["Limit"]
    C["(Page - 1) × Limit"]
    D["Skip"]

    A --> C
    B --> C
    C --> D
```

---

# Sorting

## Ascending

```ts
orderBy: {
  createdAt: "asc",
}
```

Oldest first.

---

## Descending

```ts
orderBy: {
  createdAt: "desc",
}
```

Newest first.

```mermaid
flowchart LR
    A["Database Rows"]
    B["orderBy"]
    C["Sorted Results"]

    A --> B --> C
```

---

# Counting Records

Useful for pagination.

```ts
const total =
  await prisma.user.count();
```

Result:

```txt
245
```

Now you know:

```txt
How many users exist
```

```mermaid
flowchart LR
    A["count()"]
    B["Database"]
    C["245"]

    A --> B --> C
```

---

# Relationships

Prisma can load related data.

Example:

```txt
Team
↓
Members
```

---

## Include Related Data

```ts
await prisma.team.findUnique({
  where: {
    id: 1,
  },
  include: {
    members: true,
  },
});
```

Flow:

```mermaid
flowchart LR
    A["Find Team"]
    B["Load Members"]
    C["Return Everything"]

    A --> B --> C
```

---

## Example Result

```txt
Team
├── id
├── name
└── members
```

Instead of making multiple requests.

---

# What We Built
---

# Typical Backend Flow

```mermaid
flowchart LR
    A["Request"]
    B["Validation"]
    C["Authorization"]
    D["Prisma Query"]
    E["Database"]
    F["Response"]

    A --> B --> C --> D --> E --> F
```

Notice how Prisma sits in the middle.

It doesn't decide business rules.

It just talks to the database.

---

## Common Prisma Methods

|Method|Purpose|
|---|---|
|create|Create row|
|findMany|Get many rows|
|findUnique|Get one row|
|update|Update row|
|delete|Delete row|
|count|Count rows|

---

## Request → Prisma → Database Lifecycle

```mermaid
flowchart LR
    A["Request"]
    B["Route Handler"]
    C["Prisma"]
    D[("PostgreSQL")]
    E["Response"]

    A --> B --> C
    C --> D
    D --> C
    C --> E
```

---


## Flowchart

```mermaid
flowchart TD
    A["Prisma"]

    A --> B["create()"]
    A --> C["findMany()"]
    A --> D["findUnique()"]
    A --> E["update()"]
    A --> F["delete()"]

    B --> G["Database"]
    C --> G
    D --> G
    E --> G
    F --> G
```