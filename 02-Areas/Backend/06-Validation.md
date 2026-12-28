---
title: 06-Validation
tags: [backend/validation]
---
## What is Validation?

Validation checks whether incoming data is acceptable before using it.

With validation:

```mermaid
flowchart LR
    A["Request"]
    B["Validation"]
    C["Database"]

    A --> B --> C
```

---

## Why Do We Need Validation?

Users can send anything.

Valid:

```json
{
  "name": "John",
  "email": "john@test.com"
}
```

Invalid:

```json
{
  "name": "",
  "email": "not-an-email"
}
```

Even worse:

```json
{}
```

Or:

```json
{
  "banana": true
}
```

The server should reject bad data before it reaches business logic.

---

## What Should Be Validated?

### Request Body

```json
{
  "name": "John"
}
```

---

### Route Params

`/api/users/15`

Validate: `15`

---

### Query Params

`?page=2`

Validate: `2`

```mermaid
flowchart LR
    A["Request Body"]
    B["Route Params"]
    C["Query Params"]

    A --> D["Validation"]
    B --> D
    C --> D
```

---

## Life Before Validation

Imagine:

```ts
const body = await req.json();
```

Then:

```ts
body.email
```

What if:

```json
{}
```

was sent?

Now your code breaks or behaves unexpectedly.

```mermaid
flowchart LR
    A["Incoming Data"]
    B["Business Logic"]
    C["Unexpected Error"]

    A --> B --> C
```

---

## Using Zod

We use Zod to describe what valid data looks like.

Example:

```ts
const createUserSchema = z.object({
  name: z.string(),
  email: z.email(),
});
```

Meaning:

```txt
name must be text
email must be a valid email
```

---

## Parsing Data

```ts
const result =
  createUserSchema.safeParse(body);
```

Zod checks:

```txt
Does body match the schema?
```


---

## Success

Input:

```json
{
  "name": "John",
  "email": "john@test.com"
}
```

Result:

```ts
result.success === true
```

---

## Failure

Input:

```json
{
  "name": "",
  "email": "abc"
}
```

Result:

```ts
result.success === false
```

```mermaid
flowchart LR
    A["Input Data"]
    B["safeParse()"]
    C{"Valid?"}

    A --> B --> C
    C -->|Yes| D["success = true"]
    C -->|No| E["success = false"]
```

---

## Common Pattern

```ts
const parsed =
  createUserSchema.safeParse(body);

if (!parsed.success) {
  return Response.json(
    {
      error: "Invalid input",
      %% error: parsed.error.issues %%
    },
    {
      status: 400,
    }
  );
}
```

Only continue if validation succeeds.

---

## Validation Flow

```mermaid
flowchart LR
    A["Read Input"]
    B["Validate"]
    C{"Valid?"}
    D["Continue"]
    E["Return 400"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

## Using Parsed Data

Instead of:

```ts
body.name
```

Use:

```ts
parsed.data.name
```

Reason: `parsed.data is guaranteed to match the schema`


```mermaid
flowchart LR
    A["Raw Body"]
    B["Validation"]
    C["parsed.data"]

    A --> B --> C
```

---

## Body Validation Example

Request:

```json
{
  "name": "John",
  "email": "john@test.com"
}
```

Flow:

```mermaid
flowchart LR
    A["Read Body"]
    B["Validate"]
    C["Create User"]
    D["Return User"]

    A --> B --> C --> D
```

---

## Route Param Validation

Route: `/api/users/15`

Read:

```ts
const { id } = await params;
```

Validate:
	`Is it a number?`
	`Is it positive?`

Bad: `/api/users/abc`

Response:

```txt
400 Bad Request
```

```mermaid
flowchart LR
    A["id = 'abc'"]
    B["Convert / Validate"]
    C{"Valid?"}
    D["Find User"]
    E["400 Response"]

    A --> B --> C
    C -->|Yes| D
    C -->|No| E
```

---

## Query Param Validation

Request:
	`?page=2&limit=10`

Schema:

```ts
const querySchema =
  z.object({
    page: z.coerce.number().min(1),
    limit: z.coerce.number().min(1),
  });
```

---

### Why `coerce`?

Query params arrive as:

```txt
"2"
"10"
```

Zod converts them into:

```txt
2
10
```

```mermaid
flowchart LR
    A["'2'"]
    B["z.coerce.number()"]
    C["2"]

    A --> B --> C
```

---

## Validation In Our Project

We eventually reached a flow like:

```mermaid
flowchart LR
    A["Request"]
    B["Read Data"]
    C["Zod Validation"]
    D["Business Logic"]
    E["Database"]
    F["Response"]

    A --> B --> C --> D --> E --> F
```

This became the standard pattern for almost every route.

---

## Reusable Schemas

Instead of:

```ts
export async function POST() {
  // validation
}
```

inside every route,

create:

```txt
schemas/
```

Example:

```txt
schemas
├── user.schema.ts
├── team.schema.ts
└── auth.schema.ts
```

Then import:

```ts
import {
  createUserSchema,
} from "@/schemas/user.schema";
```

One source of truth.

```mermaid
flowchart LR
    A["Route"]
    B["User Schema"]
    C["Team Schema"]
    D["Auth Schema"]

    A --> B
    A --> C
    A --> D
```

---

## Validation vs Authorization

### Validation

Checks:

```txt
Is the data valid?
```

Example:

```json
{
  "email": "abc"
}
```

Invalid email.

---

### Authorization

Checks:

```txt
Can this user do this?
```

Example:

```txt
User tries deleting another user
```

Data is valid.

Action is not allowed.

```mermaid
flowchart LR
    A["Incoming Request"]

    A --> B["Validation"]
    A --> C["Authorization"]

    B --> D["Is Data Valid?"]
    C --> E["Is Action Allowed?"]
```

---

## Common Validation Rules

### Required Field

```ts
z.string().min(1)
```

Meaning:

```txt
Cannot be empty
```

---

### Email

```ts
z.email()
```

Meaning:

```txt
Must look like an email
```

---

### Positive Number

```ts
z.number().positive()
```

Meaning:

```txt
Must be greater than 0
```

---

### Enum

```ts
z.enum([
  "OWNER",
  "ADMIN",
  "MEMBER",
]);
```

Meaning:

```txt
Only these values are allowed
```

```mermaid
flowchart LR
    A["Input"]
    B["Validation Rule"]
    C["Accepted"]
    D["Rejected"]

    A --> B
    B --> C
    B --> D
```

---

## Typical Route Structure

```ts
export async function POST(
  req: Request
) {
  const body =
    await req.json();

  const parsed =
    schema.safeParse(body);

  if (!parsed.success) {
    return Response.json(
      {
        error: "Invalid input",
      },
      {
        status: 400,
      }
    );
  }

  // business logic
}
```

---

## Validation Lifecycle

```mermaid
flowchart LR
    A["Request"]
    B["Read Data"]
    C["Validate"]
    D{"Valid?"}
    E["400 Response"]
    F["Business Logic"]
    G["Database"]
    H["Response"]

    A --> B --> C --> D
    D -->|No| E
    D -->|Yes| F
    F --> G --> H
```

---

## Flowchart

```mermaid
flowchart LR
    A["Incoming Data"]
    B["Validation"]
    C{"Result"}

    D["Continue"]
    E["400 Error"]

    A --> B --> C
    C -->|Valid| D
    C -->|Invalid| E
```
