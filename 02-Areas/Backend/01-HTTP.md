---
title: 01-HTTP
updated_at: 1780820117
tags: [backend/http]
pinned: false
links: []
original_ext: null
---
## What is HTTP?

HTTP is the language used by the browser and server to talk to each other.

```mermaid

flowchart TD

A[Browser] -->|Request| B[Server]

B -->|Response| A
```
## Example

User opens: /users

Browser sends: GET /users

Server responds:
```json
[
   {
      "id": 1,
      "name": "John"
   }
]
```


## Request

A request is something the client sends.

| Part    | Purpose                |
| ------- | ---------------------- |
| Method  | What action to perform |
| URL     | Where to go            |
| Headers | Extra information      |
| Body    | Data being sent        |

Example:
POST /users

Body:
```json
{
   "name": "John"
}
```

## Response

A response is what the server sends back.

| Part        | Purpose           |
| ----------- | ----------------- |
| Status Code | Result            |
| Headers     | Extra information |
| Body        | Returned Data     |

Example:
Status Code: 201 Created
```json
{
   "id": 1,
   "name": "John"
}
```

Common HTTP Methods

| Method | Purpose             |
| ------ | ------------------- |
| GET    | Read data           |
| POST   | Create data         |
| PATCH  | Update part of data |
| PUT    | Replace data        |
| DELETE | Remove data         |

CRUD Mapping

| Action | Method      |
| ------ | ----------- |
| Create | POST        |
| Read   | GET         |
| Update | PATCH / PUT |
| Delete | DELETE      |
