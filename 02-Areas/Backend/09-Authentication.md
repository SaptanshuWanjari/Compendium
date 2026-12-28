---
title: 09-Authentication
tags: [backend/authentication]
---
## What is Authentication?

Authentication answers:

```txt
Who are you?
```

The server must know who is making the request.

---

## Example

User enters:

```txt
Email
Password
```

Server checks:

```txt
Does this user exist?
↓
Is the password correct?
```

If yes:

```txt
User is authenticated
```

---

## Authentication vs Authorization

### Authentication

Checks:

```txt
Who are you?
```

Example:

```txt
Login successfully
```

Authentication passed.

---

### Authorization

Checks:

```txt
What are you allowed to do?
```

Example:

```txt
Delete another user's account
```

Data may be valid.

The action may not be allowed.

---

## Login Flow

```mermaid
flowchart LR
    A["Email + Password"]
    B["Validate Input"]
    C["Find User"]
    D["Compare Password"]
    E["Create Session"]
    F["Success"]

    A --> B --> C --> D --> E --> F
```

---

## Why Not Send Password Every Request?

Bad:

```txt
Request 1
Email + Password

Request 2
Email + Password

Request 3
Email + Password
```

Instead:

```txt
Login Once
↓
Receive Session
↓
Use Session For Future Requests
```

Authentication happens once.

The session handles future requests.

---

# Sessions

A session represents a logged-in user.

Example:

|id|userId|
|---|---|
|abc123|5|

Meaning:

```txt
Session abc123 belongs to User 5
```


---

# Password Hashing

Never store: `password123` in the database.

Store a hash instead.

| email                                 | passwordHash |
| ------------------------------------- | ------------ |
| [john@test.com](mailto:john@test.com) | xh29sk1...   |

---

## Why?

If database data leaks:

Bad:

```txt
password123
```

Everyone can read it.

---

Better:

```txt
xh29sk1...
```

Not directly usable.

---

## Signup Flow

```mermaid
flowchart LR
    A["Password"]
    B["Hash Password"]
    C["Store Hash"]

    A --> B --> C
```

---

## Login Flow

```mermaid
flowchart LR
    A["Password"]
    B["Compare With Hash"]
    C{"Match?"}
    D["Login"]
    E["Reject"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

# Cookies

A cookie is a small piece of data stored by the browser.

Example:

```txt
sessionId=abc123
```

Stored in the browser.

---

## Getting Current User

Most protected routes start with:

```txt
Read Cookie
↓
Find Session
↓
Find User
```

Result:

```txt
Current User
```

or

```txt
Not Logged In
```

---

## Example

Request:

```txt
GET /api/users/me
```

Flow:

```mermaid
flowchart LR
    A["Cookie"]
    B["Session"]
    C["User"]
    D["Return User"]

    A --> B --> C --> D
```

---

# Protected Routes

### Public Routes

```txt
POST /auth/login
POST /auth/register
```

No login required.

---

### Protected Routes

```txt
GET /users
DELETE /users/1
POST /teams
```

Login required.

---

Flow:

```txt
Request
↓
Get Current User
↓
Authenticated?
↓
Continue
```

---

# Logout

Request:

```txt
POST /auth/logout
```

Flow:

```txt
Read Session
↓
Delete Session
↓
Clear Cookie
↓
Logged Out
```

After logout:

```txt
Cookie Invalid
↓
Session Missing
↓
Not Logged In
```

---

# Session Lifecycle

```mermaid
flowchart LR
    A["Login"]
    B["Validate Credentials"]
    C["Create Session"]
    D["Store Cookie"]
    E["Future Requests"]
    F["Find Session"]
    G["Find User"]
    H["Authenticated"]

    A --> B --> C --> D --> E --> F --> G --> H
```

---
