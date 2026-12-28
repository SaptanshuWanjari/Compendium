---
title: 10-Authorization
tags: [backend/authorization]
---

## Purpose

Authorization answers:

```txt
What is this user allowed to do?
```

Authentication identifies the user.

Authorization determines permissions.

---

## Authentication vs Authorization

Authentication:

```txt
Who are you?
```

Authorization:

```txt
What can you do?
```

Example:

```txt
User logs in successfully
```

Authentication passed.

Example:

```txt
User tries deleting another user's account
```

Authorization decides whether that action is allowed.

---

## Core Idea

Being logged in is not enough.

Example:

```txt
User A
↓
Tries to delete User B
```

The server must determine whether that action is allowed.

---

## Common Roles

### Owner

Can manage everything.

```txt
Create Team
Delete Team
Manage Members
```

### Admin

Can manage most resources.

```txt
Manage Members
Manage Projects
Manage Tasks
```

### Member

Limited access.

```txt
View Data
Create Own Work
```

---

## Authorization Flow

```mermaid
flowchart LR
    A["Request"]
    B["Current User"]
    C["Permission Check"]
    D{"Allowed?"}
    E["Business Logic"]
    F["403 Forbidden"]

    A --> B --> C --> D
    D -->|Yes| E
    D -->|No| F
```

---

## Ownership Checks

Some actions depend on ownership.

Example:

```txt
Delete User
```

Allowed if:

```txt
Current User == Target User
```

or

```txt
Current User is Admin
```

Example:

```ts
if (
  currentUser.id !== targetUser.id &&
  currentUser.role !== "ADMIN"
) {
  throw new ForbiddenError();
}
```

---

## Team Authorization

Example:

```txt
Get Team Members
```

Check:

```txt
Is user a member of this team?
```

If not:

```txt
403 Forbidden
```

---

## Membership-Based Access

Many permissions are determined through team membership.

```txt
User
↓
Membership
↓
Team
```

Example:

```txt
Can View Team?
↓
Check Membership
↓
Allowed / Denied
```

---

## Authorization Helpers

Instead of repeating checks everywhere:

```txt
requireAuth()

requireAdmin()

requireOwnerOrAdmin()

requireTeamMember()
```

Keep permission logic centralized.

Benefits:

- Reusable
- Consistent
- Easier to maintain

---

## Status Codes

|Code|Meaning|
|---|---|
|401|Not logged in|
|403|Logged in but not allowed|

### Difference

```txt
401
↓
No identity
```

```txt
403
↓
Identity exists
But lacks permission
```

---

## Important Rules

### Validate First

```txt
Validate Input
↓
Check Permissions
↓
Business Logic
```

### Never Trust Client Claims

Bad:

```json
{
  "role": "ADMIN"
}
```

The server must determine permissions from the database.

Never trust role values sent by the client.

### Centralize Permission Logic

Bad:

```txt
Permission checks scattered across routes
```

Good:

```txt
Permission helpers reused everywhere
```

---
