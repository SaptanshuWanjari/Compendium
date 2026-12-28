---
title: 05-Query-Parameters
tags: [backend/api]
---
## What are Query Parameters?

Query parameters are extra information added to a URL.

Example:

```txt
/api/users?page=2
```

Here:

```txt
page=2
```

is a query parameter.

---

## Why do we need them?

Route params identify a resource.

Example:

```txt
/api/users/15
```

Meaning:

```txt
Get user 15
```

Query params modify how data is returned.

Example:

```txt
/api/users?page=2
```

Meaning:

```txt
Get users
But return page 2
```

```mermaid
flowchart LR
    A["/api/users/15"] --> B["Which User?"]

    C["/api/users?page=2"] --> D["How Should Data Be Returned?"]
```

---

## Structure

```txt
/path?key=value
```

Examples:

```txt
/api/users?page=2

/api/users?limit=10

/api/users?role=ADMIN

/api/users?search=john
```

---

## Multiple Query Parameters

```txt
/api/users?page=2&limit=10
```

Contains:

```txt
page = 2
limit = 10
```

Another example:

```txt
/api/users?page=2&limit=10&role=ADMIN
```

Contains:

```txt
page = 2
limit = 10
role = ADMIN
```

```mermaid
flowchart LR
    A["/api/users?page=2&limit=10&role=ADMIN"]

    A --> B["page = 2"]
    A --> C["limit = 10"]
    A --> D["role = ADMIN"]
```

---

## Reading Query Parameters

Next.js gives access through the URL.

```ts
const { searchParams } =
  new URL(req.url);
```

Read a value:

```ts
const page =
  searchParams.get("page");
```

Example:

Request:

```txt
/api/users?page=2
```

Code:

```ts
const page =
  searchParams.get("page");
```

Value:

```txt
"2"
```

Flow:

```mermaid
flowchart LR
    A["Request URL"]
    B["new URL(req.url)"]
    C["searchParams"]
    D["get('page')"]
    E["'2'"]

    A --> B --> C --> D --> E
```

---

## Query Parameters Are Strings

Just like route params.

Example:

```txt
?page=10
```

Result:

```ts
"10"
```

not

```ts
10
```

---

## Converting Values

```ts
const page = Number(
  searchParams.get("page")
);
```

Result:

```txt
"2" → 2
```

```mermaid
flowchart LR
    A["'2'"]
    B["Number()"]
    C["2"]

    A --> B --> C
```

---

## Missing Query Parameters

Request:

```txt
/api/users
```

Code:

```ts
searchParams.get("page");
```

Result:

```ts
null
```

Common pattern:

```ts
const page =
  Number(
    searchParams.get("page")
  ) || 1;
```

If page is missing:

```txt
1
```

becomes the default.

```mermaid
flowchart LR
    A["searchParams.get('page')"]
    B{"Exists?"}
    C["Use Value"]
    D["Default = 1"]

    A --> B
    B -->|Yes| C
    B -->|No| D
```

---

## Real Project Example

### Pagination

Request:

```txt
/api/users?page=2&limit=10
```

Flow:

```mermaid
flowchart LR
    A["Request"]
    B["Read Page"]
    C["Read Limit"]
    D["Fetch Records"]
    E["Return Records"]

    A --> B --> C --> D --> E
```

---

## Filtering

Request:

```txt
/api/users?role=ADMIN
```

Flow:

```mermaid
flowchart LR
    A["Read Role"]
    B["Filter Users"]
    C["Return Matches"]

    A --> B --> C
```

---

## Search

Request:

```txt
/api/users?search=john
```

Flow:

```mermaid
flowchart LR
    A["Read Search Term"]
    B["Search Database"]
    C["Return Matches"]

    A --> B --> C
```

---

## Combining Everything

Request:

```txt
/api/users?page=2&limit=10&role=ADMIN
```

Flow:

```mermaid
flowchart LR
    A["Read Page"]
    B["Read Limit"]
    C["Read Role"]
    D["Build Query"]
    E["Return Results"]

    A --> B --> C --> D --> E
```

This is very close to what you already built.

---

## Validation

Never trust query params.

User can send:

```txt
?page=abc
?page=-100
?limit=999999
```

Validate before using.

```mermaid
flowchart LR
    A["Raw Query Param"]
    B["Validate"]
    C{"Valid?"}
    D["Use Value"]
    E["400 Bad Request"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

## What We Did

Instead of manually checking:

```ts
const page = Number(
  searchParams.get("page")
);
```

and

```ts
const limit = Number(
  searchParams.get("limit")
);
```

for every route,

we used Zod.

```ts
querySchema.safeParse(...)
```

Flow:

```mermaid
flowchart LR
    A["Raw Query Params"]
    B["Zod Validation"]
    C["Validated Data"]

    A --> B --> C
```

Much cleaner.

---

## Route Params vs Query Params

### Route Params

```txt
/api/users/15
```

Meaning:

```txt
Which user?
```

### Query Params

```txt
/api/users?page=2
```

Meaning:

```txt
How should users be returned?
```

```mermaid
flowchart LR
    A["/api/users/15"]
    B["Specific Resource"]

    C["/api/users?page=2"]
    D["Options / Filters"]

    A --> B
    C --> D
```

---

## Example

```txt
/api/teams/5/members?page=2
```

Route param:

```txt
teamId = 5
```

Query param:

```txt
page = 2
```

Meaning:

```txt
Get members of team 5
Return page 2
```

```mermaid
flowchart LR
    A["/api/teams/5/members?page=2"]

    A --> B["teamId = 5"]
    A --> C["page = 2"]

    B --> D["Which Team?"]
    C --> E["Which Page?"]
```

---

## Typical Backend Flow

```mermaid
flowchart LR
    A["Request"]
    B["Read Query Params"]
    C["Validate"]
    D["Build Database Query"]
    E["Return Response"]

    A --> B --> C --> D --> E
```

---

## Common Query Parameters

|Parameter|Purpose|
|---|---|
|page|Current page|
|limit|Items per page|
|search|Search text|
|role|Filter by role|
|sort|Sort field|
|order|asc / desc|

---

## Real Example From Your Project

```txt
GET /api/teams/5/members?page=1&limit=10&role=ADMIN
```

Backend flow:

```mermaid
flowchart LR
    A["teamId from Route Params"]
    B["page from Query Params"]
    C["limit from Query Params"]
    D["role from Query Params"]
    E["Validate Everything"]
    F["Database Query"]
    G["Return Results"]

    A --> B --> C --> D --> E --> F --> G
```

---

## Excalidraw Sketch

```mermaid
flowchart LR
    A["/api/users?page=2&limit=10"]
    B["page = 2"]
    C["limit = 10"]
    D["Validate"]
    E["Database Query"]
    F["Response"]

    A --> B
    A --> C

    B --> D
    C --> D

    D --> E --> F
```

---

## Quick Summary

```txt
Query params come from the URL

Read with:
searchParams.get()

Query params are strings

Validate before use

Used for:
- Pagination
- Filtering
- Searching
- Sorting

Examples:

/users?page=2
/users?limit=10
/users?search=john
/users?role=ADMIN
```