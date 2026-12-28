---
title: 02-NextJS-API-Routes
tags: [backend/nextjs]
---
## What is an API Route?

An API Route is a file that receives requests and returns responses.

Think of it as a door to your backend.

```mermaid
flowchart LR
A[Client] --> |API Route| B[Database]

```
## Why do we need Routes?

Without it anyone can access the DB

Routes adds the validation, checks permissions, what response to send

## Route Handlers

### GET 

Route: `/api/users`

```js
export async function GET(){
	return Response.json({
		message:"Hello World"
	})
}
```

Requst: `GET /api/users/`

Response:
```json
{ "message" : "Hello World" }
```

### POST Route

Route: `api/users`

```js
export async function POST(req: Request) { 
	const body = await req.json();
    return Response.json(body);
}
```

Request:

```http
POST /api/users
```

Body:

```json
{  "name": "John"}
```

Response:

```json
{  "name": "John"}
```

## Multiple Methods In Same File

One route can handle multiple methods.

```js
export async function GET() {}
export async function POST() {}
export async function PATCH() {}
export async function DELETE() {}
```

Next.js automatically calls the correct function.


## Dynamic Routes

Used when part of the URL changes.

```
app
└── api
    └── users
        └── [id] 
            └── route.ts
```

Examples:

```
/api/users/1
/api/users/5
/api/users/99
```

All use the same route handler.

## Route Parameters

Next.js passes params to the handler.

```ts
type Params = {  
	params: Promise<{
	    id: string;
    }>;
};

export async function GET(  req: Request,  { params }: Params){
	const { id } = await params;  
	return Response.json({ id });
}
```

Request:

```
/api/users/42
```

Response:

```json
{  "id": "42"}
```

```mermaid
flowchart TD

A[Request arrives] --> B[Route Handler]

B --> C[Read params]

C --> D[Read body]

D --> E[Business logic]

E --> F[Response]
```

## Folder - URL Mapping

| Folder                                  | URL                        |
| --------------------------------------- | -------------------------- |
| app/api/users/route.ts                  | /api/users                 |
| app/api/teams/route.ts                  | /api/teams                 |
| app/api/users/[userId]/route.ts         | /api/users/:id             |
| app/api/teams/[teamId]/members/route.ts | /api/teams/:teamId/members |

## Convention
### Collection Route

Works with many records.
```
/api/users/api/teams/api/projects
```

Usually:
```http
GET
POST
```

---
### Single Resource Route

Works with one record.
```
/api/users/:id/api/teams/:id
```

Usually:
```http
GET
PATCH
DELETE
```

```mermaid
flowchart TD
    A["route.ts"]
    B["/api/users/123"]
    C["GET Handler"]
    D["Prisma: Find User"]
    E["JSON Response"]

    A --> B
    B --> C
    C --> D
    D --> E
```
