---
title: 03-Request-Response
tags: [backend/http]
---
## What is a Request?

A **request** is information sent by the client to the server.

Example:

```mermaid
flowchart LR
    A[Browser] -->|POST /api/users| B[Server]
```

The server receives that request and decides what to do.

---

## What is a Response?

A **response** is what the server sends back to the client.

```mermaid
flowchart LR
    A[Browser] -->|Request| B[Server]
    B -->|Response| A
```

Every request should end with a response.

---

## Request Object

In Next.js Route Handlers:

```ts
export async function POST(req: Request) {

}
```

`req` contains information about the request.

Common things you read:
- Body
- URL
- Query Parameters
- Headers

---

## Reading JSON Body

Client sends:

```json
{
  "name": "John",
  "email": "john@test.com"
}
```

Read it:

```ts
const body = await req.json();
```

Result:

```ts
{
  name: "John",
  email: "john@test.com"
}
```

---

## Typical Create Flow

```ts
export async function POST(req: Request) {
  const body = await req.json();

  return Response.json(body);
}
```

Flow:

```mermaid
flowchart LR
    A[Request]
    B[Read Body]
    C[Process Data]
    D[Send Response]

    A --> B --> C --> D
```

---

## Returning JSON

Most APIs return JSON.

```ts
return Response.json({
  message: "Success"
});
```

Response:

```json
{
  "message": "Success"
}
```

---

## Returning Status Codes

### Success

```ts
return Response.json(
  { message: "Created" },
  { status: 201 }
);
```

### Bad Request

```ts
return Response.json(
  { error: "Invalid data" },
  { status: 400 }
);
```

### Not Found

```ts
return Response.json(
  { error: "User not found" },
  { status: 404 }
);
```

### Common HTTP Status Codes

| Code | Meaning               |
| ---- | --------------------- |
| 200  | OK                    |
| 201  | Created               |
| 400  | Bad Request           |
| 401  | Unauthorized          |
| 403  | Forbidden             |
| 404  | Not Found             |
| 500  | Internal Server Error |

---

## Common Pattern

### Success

```ts
return Response.json(data);
```

### Error

```ts
return Response.json(
  { error: "Something went wrong" },
  { status: 400 }
);
```

---

## Try Catch

Backend code can fail.

Examples:

- Database down
- Invalid input
- User not found
- Unexpected bug

Use:
```ts
try {

} catch (error) {

}
```

---

## Typical Route Structure

```ts
export async function POST(req: Request) {
  try {
    const body = await req.json();

    return Response.json(body, {
      status: 201,
    });
  } catch {
    return Response.json(
      {
        error: "Internal server error",
      },
      {
        status: 500,
      }
    );
  }
}
```

Flow:

```mermaid
flowchart LR
    A[Request]
    B[Read Body]
    C[Process Logic]
    D[Return Success]

    A --> B --> C --> D
```

---

## Real Project Example

### Create User

Endpoint:

```http
POST /api/users
```

Flow:

```mermaid
flowchart LR
    A[Receive Request]
    B[Read Body]
    C[Validate Body]
    D[Create User]
    E[Return Created User]

    A --> B --> C --> D --> E
```

Example:

```ts
export async function POST(req: Request) {
  const body = await req.json();

  const user = await prisma.user.create({
    data: {
      name: body.name,
      email: body.email,
    },
  });

  return Response.json(user, {
    status: 201,
  });
}
```

---

## Error Flow

Validation fails before creating the user.

```mermaid
flowchart LR
    A[Receive Request]
    B[Read Body]
    C[Validate Body]
    D[Validation Failed]
    E[Return 400 Bad Request]

    A --> B --> C --> D --> E
```

Example:

```ts
if (!body.email) {
  return Response.json(
    {
      error: "Email is required",
    },
    {
      status: 400,
    }
  );
}
```

---

## Complete Request Lifecycle

```mermaid
flowchart TD
    A[Client]
    B[Route Handler]
    C[Read Request]
    D[Validate]
    E[Business Logic]
    F[(Database)]
    G[JSON Response]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> A
```
