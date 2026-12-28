---
title: 14-Team-Management-System
tags: [backend/team-management]
---
## Purpose

Allow users to belong to teams and control access through memberships.

---

## Problem

A user can belong to multiple teams.

A team can contain multiple users.

```txt
User A → Team X
User A → Team Y

User B → Team X
```

A direct `teamId` on the user is not enough.

---

## Solution

Use a membership table between users and teams.

```mermaid
flowchart LR
    A["User"]
    B["Membership"]
    C["Team"]

    A --> B --> C
```

This creates a many-to-many relationship.

---

## Membership Record

Each membership represents:

```txt
One User
+
One Team
+
One Role
```

Example:

|userId|teamId|role|
|---|---|---|
|1|10|OWNER|
|2|10|ADMIN|
|3|10|MEMBER|

---

## Team Roles

### OWNER

Highest permission level.

```txt
Manage Team
Manage Members
Delete Team
```

### ADMIN

Management role.

```txt
Manage Members
Manage Projects
Manage Tasks
```

### MEMBER

Basic access.

```txt
View Team Data
Work On Assigned Items
```

---

## Team Creation

Creating a team usually involves two records.

```txt
Create Team
↓
Create Membership
↓
OWNER
```

The creator becomes the team owner.

---

## Membership-Based Access

Access is determined through membership records.

Example:

```txt
User requests team resource
↓
Find membership
↓
Allow / Deny
```

Knowing a team ID is not enough.

A membership must exist.

---

## Common Permission Levels

### Team Member

Requires:

```txt
Membership exists
```

### Team Admin

Requires:

```txt
Role = ADMIN or OWNER
```

### Team Owner

Requires:

```txt
Role = OWNER
```

---

## Team Roles Belong To Memberships

Roles should live on the membership record.

Good:

```txt
Membership.role
```

Not:

```txt
User.role
```

Because the same user can have different roles in different teams.

Example:

```txt
User 1

OWNER  → Team A
MEMBER → Team B
ADMIN  → Team C
```

---

## Authorization Helpers

Instead of repeating checks everywhere:

```txt
requireTeamMember()

requireTeamAdmin()

requireTeamOwner()
```

Keep permission logic centralized and reusable.

---

## Important Rules

### Membership Controls Access

Access comes from:

```txt
Membership Record
```

not from request data.

### Always Verify Membership

Bad:

```txt
User knows team ID
↓
Allow access
```

Good:

```txt
User knows team ID
↓
Check membership
↓
Allow access
```

### One User, Many Teams

A user can belong to:

```txt
1 team
10 teams
100 teams
```

The membership table makes all of these possible.
