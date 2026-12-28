---
title: 15-Transactions
tags: [backend/database]
---
## Purpose

Make multiple database operations succeed or fail together.

---

## Problem

Some actions require multiple database operations.

Example:

```txt
Create Team
↓
Create Owner Membership
```

What happens if:

```txt
Create Team         ✅
Create Membership   ❌
```

Final state:

```txt
Team exists
No owner exists
```

The data is now inconsistent.

---

## Core Idea

A transaction treats multiple operations as a single unit.

```txt
Operation 1
Operation 2
Operation 3
```

Either:

```txt
All succeed
```

or:

```txt
All fail
```

Nothing in between.

---

## Transaction Flow

```mermaid
flowchart LR
    A["Start Transaction"]
    B["Run Operations"]
    C{"Success?"}
    D["Commit"]
    E["Rollback"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

## Terms

|Term|Meaning|
|---|---|
|Transaction|Group of operations|
|Commit|Save changes|
|Rollback|Undo changes|

---

## Team Creation Example

Without a transaction:

```txt
Create Team         ✅
Create Membership   ❌
```

Result:

```txt
Broken data
```

With a transaction:

```txt
Create Team         ✅
Create Membership   ❌
↓
Rollback
```

Result:

```txt
Nothing saved
```

---

## Prisma Transaction

Example:

```ts
await prisma.$transaction(
  async (tx) => {
    const team =
      await tx.team.create({
        data: {
          name: "Backend Team",
        },
      });

    await tx.teamMember.create({
      data: {
        teamId: team.id,
        userId: user.id,
        role: "OWNER",
      },
    });
  }
);
```

Both operations succeed together.

---

## Common Use Cases

### Team Creation

```txt
Create Team
↓
Create Owner Membership
```

### User Deletion

```txt
Delete Sessions
↓
Delete User
```

### Project Setup

```txt
Create Project
↓
Create Default Settings
↓
Create Permissions
```

---

## Important Rules

### Use Transactions For Related Operations

Good:

```txt
Operation A depends on Operation B
```

If one fails, the other should not be saved.

---

### Keep Transactions Small

Good:

```txt
2-5 related operations
```

Avoid putting long-running or unrelated work inside a transaction.

---

### Transactions Protect Data Consistency

The goal is not performance.

The goal is preventing partially completed operations.

Example:

```txt
Team exists
But owner does not
```

should never be possible.

---

# Summary

Transaction Rules

Use a transaction when multiple DB operations
belong to one business action.

Good examples:
- Create team + owner membership
- Remove member + unassign tasks
- Accept invitation + create membership

Not needed:
- Single create
- Single update
- Single delete

Promise.all
- For independent operations
- Mainly for performance
- Does not provide rollback

Transaction
- For consistency
- Rolls back all operations if one fails

Some reads belong inside transactions
when they are part of validation.

Example:
- Count owners
- Check balance
- Check inventory

Transactions protect one business action.

They do not automatically prevent race conditions between concurrent requests.
