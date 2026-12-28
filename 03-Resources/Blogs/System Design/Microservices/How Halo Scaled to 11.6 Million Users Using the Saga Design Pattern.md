---
title: How Halo Scaled to 11.6 Million Users Using the Saga Design Pattern 
source: https://newsletter.systemdesign.one/p/saga-design-pattern
author:
  - "[[Neo Kim]]"
published: 2024-07-04
created: 2026-07-29
description: How Halo Scaled to 11.6 Million Users Using the Saga Design Pattern
tags:
  - clippings
  - blogs/SystemDesign/Microservices
---
### #51: Break Into Saga Design Pattern (4 Minutes)
---

Saga designpattern is often used to achieve data consistency and reliability in distributed systems. Microsoft now owns the Halo game series.

Once upon a time, a game development company named Bungie made a strategy game.

Yet they didn’t have success with it.

So they pivoted to create a shooting game and called it Halo.

They used a *single* SQL database to store the entire game data.

But their growth rate was incredible.

![saga design pattern](https://substackcdn.com/image/fetch/$s_!SSLK!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F21f223f3-7250-43cf-ba89-25fc687acd6e_1200x630.gif)

saga design pattern

And it became difficult to store all data in a single database.

So they set up a [NoSQL](https://learn.microsoft.com/en-us/azure/storage/tables/table-storage-overview) database and *partitioned* it.

While each game can have up to 32 players.

And each player’s data gets stored in a different database partition.

![Storing Game Data Across Database Partitions](https://substackcdn.com/image/fetch/$s_!SMjd!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9d7599aa-b376-4d23-be83-49e25c5e5d01_1353x902.png)

Storing Data Across Database Partitions

Although it temporarily solved their scalability issue, it created new problems.

Here are some of them:

### 1\. Atomicity:

Each player in the same game must see the correct game points. That means atomic writes.

Atomicity is the idea that the writes to every partition succeed or no writes happen at all.

Yet there’s a risk of database partition failure.

This means a failed partition will have wrong data due to missing writes.

So it’s hard to achieve atomicity with a partitioned database.

### 2\. Consistency:

Consistency means changing data from one valid state to another valid state.

Yet there’s a risk of network latency and network failures.

That means some partitions will contain outdated data.

So it’s hard to achieve consistency with a partitioned database.

---

## Saga Design Pattern

They wanted a simple & scalable failure management pattern.

So they set up Saga.

Here’s how Saga works:

### 1\. Divide & Conquer:

It splits a [transaction](https://en.wikipedia.org/wiki/Database_transaction) into sub-transactions.

And assigns a separate sub-transaction to each database partition.

That means it still looks like a single transaction.

![Saga Applying Compensating Transactions on a Failed Sub-Transaction](https://substackcdn.com/image/fetch/$s_!rtFY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F77a20954-9238-4744-8502-95b3ac0853e7_944x607.png)

Saga Applying Compensating Transactions after a Failed Sub-Transaction

Besides a revert action is available for each sub-transaction - **compensating** **transaction**. It’s like a correction and not an undo. For example, canceling a hotel booking instead of removing it.

- The compensating transactions get executed only if a sub-transaction fails.
- The compensating transactions must be [idempotent](https://newsletter.systemdesign.one/p/idempotent-api), so retries are possible without side effects.

### 2\. Interacting with Database Partitions:

They set up a separate service to manage sub-transactions and called it **Orchestrator**.

![Controlling Sub-Transactions Using Saga Orchestrator](https://substackcdn.com/image/fetch/$s_!NeJs!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F08de4584-6450-468e-9054-c1cfe1420bc1_844x515.png)

Saga Orchestrator Controlling Sub-Transactions

It let them:

- Control sub-transactions
- Apply compensating transactions if needed

### 3\. State Information:

It’s necessary to store each sub-transaction's state (start & end) outside Orchestrator.

Otherwise it will become a single point of failure.

So they use a durable and distributed **log**.

![Distributed Log Storing State of Saga Sub-Transactions](https://substackcdn.com/image/fetch/$s_!eCyb!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F909b42aa-1be5-4a5d-910e-cffe945682e0_2143x626.png)

Storing State of Sub-Transactions in Log

It let them:

- Track if a sub-transaction failed
- Find compensating transactions that must be executed
- Track the state of compensating transactions
- Keep the orchestrator stateless
- Recover from failures