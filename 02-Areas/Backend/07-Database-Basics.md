---
title: 07-Database-Basics
tags: [backend/database]
---
## Database In Our Project

We used:
- PostgreSQL
- Prisma ORM   

Flow:

```mermaid
flowchart LR
    A["Route Handler"]
    B["Prisma"]
    C["PostgreSQL"]

    A --> B --> C
```

---

## Relationships

Real applications have connected data.

Example:

```mermaid
flowchart LR
    A["User"]
    B["Team Membership"]
    C["Team"]

    A --> B --> C
```

A user can belong to many teams.

A team can contain many users.

---

## Example

### Users

|id|name|
|---|---|
|1|John|
|2|Alice|

### Teams

|id|name|
|---|---|
|10|Backend Team|

### Memberships

|userId|teamId|
|---|---|
|1|10|
|2|10|

---

## Why Membership Table Exists

### Bad Approach

```mermaid
flowchart LR
    A["User"]
    B["teamId"]

    A --> B
```

A user can only join one team.

---

### Better Approach

```mermaid
flowchart LR
    A["User"]
    B["Membership"]
    C["Team"]

    A --> B --> C
```

Now:

```mermaid
flowchart LR
    A["User 1"]
    B["Team A"]
    C["Team B"]

    A --> B
    A --> C
```

One user can belong to multiple teams.

---

## Database Schema

A schema describes database structure.

Example:

```txt
User
├── id
├── email
└── name

Session
├── id
├── userId
└── expiresAt
```

Think:

```txt
Blueprint
for the database
```

---

## Prisma Schema

Example:

```prisma
model User {
  id    Int    @id
  email String
  name  String
}
```

This tells Prisma:

```txt
Create a User table with these columns
```

---

## Migration

When schema changes:

```txt
Add column
Create table
Delete table
```

Database must be updated.

That's a migration.

```mermaid
flowchart LR
    A["Schema Change"]
    B["Migration"]
    C["Database Updated"]

    A --> B --> C
```

---

## Example

Add role.

### Before

```txt
User
├── id
├── email
└── name
```

### After

```txt
User
├── id
├── email
├── name
└── role
```

Migration updates the database structure.

---

## What We Created So Far

### User

```txt
User
├── id
├── email
├── passwordHash
├── name
├── role
├── createdAt
└── updatedAt
```

---

### Session

```txt
Session
├── id
├── userId
├── expiresAt
├── createdAt
└── updatedAt
```

Later:

```txt
Team
Membership
Project
Task
```

---

## Reading Data

Example:

```txt
Get User
```

Flow:

```mermaid
flowchart LR
    A["Request"]
    B["Database Query"]
    C["User Found"]
    D["Response"]

    A --> B --> C --> D
```

---

## Writing Data

Example:

```txt
Create User
```

Flow:

```mermaid
flowchart LR
    A["Request"]
    B["Insert Row"]
    C["Database"]
    D["Response"]

    A --> B --> C --> D
```

---

## Updating Data

Example:

```txt
Change Name"
```

Flow:

```mermaid
flowchart LR
    A["Find User"]
    B["Update Row"]
    C["Save"]

    A --> B --> C
```

---

## Deleting Data

Example:

```txt
Delete User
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

## Request → Database Lifecycle

```mermaid
flowchart TD
    A["Request"]
    B["Route Handler"]
    C["Prisma"]
    D[("PostgreSQL")]
    E["Response"]

    A --> B
    B --> C
    C --> D
    D --> C
    C --> E
```

---

## User ↔ Team Relationship

```mermaid
flowchart LR
    A["User"]
    B["Membership"]
    C["Team"]

    A --> B
    B --> C
```

This pattern is called a many-to-many relationship.

---

## CRUD Overview

CRUD stands for:

|Operation|Meaning|
|---|---|
|Create|Insert data|
|Read|Fetch data|
|Update|Modify data|
|Delete|Remove data|

```mermaid
flowchart TD
    A["Create"]
    B["Read"]
    C["Update"]
    D["Delete"]

    A --> E["Database"]
    B --> E
    C --> E
    D --> E
```

---

## Flowchart

```mermaid
flowchart LR
    A["User"]
    B["Membership"]
    C["Team"]

    A --> B --> C
```

```mermaid
flowchart LR
    A["Route Handler"]
    B["Prisma"]
    C["PostgreSQL"]
    D["Response"]

    A --> B --> C --> D
```
