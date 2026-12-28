---
title: 04-Route-Parameters
tags: [backend/api]
---

## What are Route Parameters?

Route parameters are values taken directly from the URL.

Example:

```txt
/api/users/1
/api/users/25
/api/users/99
```

The changing part is:

```txt
1
25
99
```

These are route parameters.

---

## Why do we need them?

Without route params:

```txt
/api/user1
/api/user2
/api/user3
```

You would need a separate route for every user.

Instead:

```txt
/api/users/[id]
```

One route handles every user.

```mermaid
flowchart LR
    A["/api/users/1"]
    B["/api/users/25"]
    C["/api/users/99"]

    A --> D["app/api/users/[id]/route.ts"]
    B --> D
    C --> D
```

---

## Creating a Dynamic Route

Folder structure:

```txt
app
└── api
    └── users
        └── [id]
            └── route.ts
```

URL examples:

```txt
/api/users/1
/api/users/2
/api/users/500
```

All hit the same file.

```mermaid
flowchart LR
    A["/api/users/1"] --> D["route.ts"]
    B["/api/users/2"] --> D
    C["/api/users/500"] --> D
```

---

## Reading Params

Next.js passes params into the route handler.

```ts
type Params = {
  params: Promise<{
    id: string;
  }>;
};
```

```ts
export async function GET(
  req: Request,
  { params }: Params
) {
  const { id } = await params;

  return Response.json({ id });
}
```

Flow:

```mermaid
flowchart LR
    A["/api/users/42"]
    B["params.id"]
    C["'42'"]

    A --> B --> C
```

---

## Example

Request:

```txt
GET /api/users/42
```

Response:

```json
{
  "id": "42"
}
```

---

## Params Are Always Strings

Even if the URL contains:

```txt
/api/users/123
```

The value is:

```ts
"123"
```

not

```ts
123
```

---

## Converting to Number

```ts
const parsedId = Number(id);
```

```mermaid
flowchart LR
    A["'123'"]
    B["Number(id)"]
    C["123"]

    A --> B --> C
```

---

## Validation Is Important

Bad request:

```txt
/api/users/abc
```

Validate before using:

```ts
const parsedId = Number(id);

if (Number.isNaN(parsedId)) {
  return Response.json(
    {
      error: "Invalid id",
    },
    {
      status: 400,
    }
  );
}
```

Flow:

```mermaid
flowchart TD
    A["id"]
    B["Number(id)"]
    C{"Valid Number?"}
    D["Continue"]
    E["400 Bad Request"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

## Reusable Validation Helpers

Instead of repeating:

```ts
const parsedId = Number(id);

if (Number.isNaN(parsedId)) {
  ...
}
```

Use helpers:

```ts
parseUserId(id);
```

Flow:

```mermaid
flowchart LR
    A["Raw Param"]
    B["parseUserId()"]
    C["Validated Number"]

    A --> B --> C
```

---

## Multiple Parameters

Folder structure:

```txt
app
└── api
    └── teams
        └── [teamId]
            └── members
                └── [userId]
                    └── route.ts
```

URL:

```txt
/api/teams/10/members/5
```

```ts
const { teamId, userId } =
  await params;
```

Values:

```txt
teamId = "10"
userId = "5"
```

Diagram:

```mermaid
flowchart LR
    A["/api/teams/10/members/5"]
    B["teamId = '10'"]
    C["userId = '5'"]

    A --> B
    A --> C
```

---

## Real Project Examples

### Get User

```txt
GET /api/users/15
```

```mermaid
flowchart LR
    A["URL"]
    B["id = '15'"]
    C["Validate"]
    D["Find User"]
    E["Return User"]

    A --> B --> C --> D --> E
```

---

### Delete User

```txt
DELETE /api/users/15
```

```mermaid
flowchart LR
    A["URL"]
    B["id = '15'"]
    C["Validate"]
    D["Delete User"]
    E["Response"]

    A --> B --> C --> D --> E
```

---

### Get Team

```txt
GET /api/teams/8
```

```mermaid
flowchart LR
    A["URL"]
    B["teamId = '8'"]
    C["Validate"]
    D["Find Team"]
    E["Response"]

    A --> B --> C --> D --> E
```

---

## Params vs Body

### Params

Come from URL.

```txt
/api/users/15
```

```ts
const { id } = await params;
```

Used for:

```txt
Which record?
```

```mermaid
flowchart LR
    A["/users/15"]
    B["id = 15"]
    C["Which User?"]

    A --> B --> C
```

---

### Body

Comes from request payload.

```json
{
  "name": "John"
}
```

```ts
const body = await req.json();
```

Used for:

```txt
What data?
```

```mermaid
flowchart LR
    A["Request Body"]
    B["req.json()"]
    C["User Data"]

    A --> B --> C
```

---

## Folder → URL Mapping

|Folder|URL|
|---|---|
|`[id]`|`/users/1`|
|`[teamId]`|`/teams/5`|
|`[userId]`|`/users/10`|
|`[teamId]/members/[userId]`|`/teams/5/members/2`|

---

## Route Param Lifecycle

```mermaid
flowchart LR
    A["URL"]
    B["Params"]
    C["Validation"]
    D["Database Query"]
    E["Response"]

    A --> B --> C --> D --> E
```

---

## Common Mistakes

### Forgetting Validation

Bad:

```ts
const parsedId = Number(id);
```

No validation.

---

### Trusting User Input

Users can send:

```txt
/users/abc
/users/hello
/users/999999999999999
```

Always validate.

---

### Mixing Params and Body

Bad:

```json
{
  "id": 15
}
```

Better:

```txt
/api/users/15
```

The URL should identify the resource.

---

## Flowchart

```mermaid
flowchart TD
    A["/api/users/15"]
    B["id = '15'"]
    C["Validate"]
    D["Database"]
    E["Response"]

    A --> B --> C --> D --> E
```