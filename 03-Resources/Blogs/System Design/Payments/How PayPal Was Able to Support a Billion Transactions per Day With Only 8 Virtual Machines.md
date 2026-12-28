---
title: How PayPal Was Able to Support a Billion Transactions per Day With Only 8 Virtual Machines
source: https://newsletter.systemdesign.one/p/actor-model
author:
  - "[[Neo Kim]]"
published: 2023-12-26
created: 2026-07-29
description: How PayPal Was Able to Support a Billion Transactions per Day With Only 8 Virtual Machines
tags:
  - clippings
  - blogs/SystemDesign/Payments
---
December 1998 - California, United States.

A team of engineers creates security software for hand-held devices.

Yet their business model failed.

So they pivoted to create an online payment service and called it PayPal.

As the number of users grew in the early days, they bought newer hardware to scale.

![Moore’s Law](https://substackcdn.com/image/fetch/$s_!N7k7!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2f636c33-4770-4eb9-bda3-8d460c4e6c83_1330x821.png)

Moore’s Law

But transistors in an integrated circuit (**IC**) stopped doubling every other year.

Put another way, the single-threaded performance gain of *Moore’s law* slowed down. So buying newer hardware couldn't solve their scalability problems.

Yet their growth rate was explosive.

And hit 1 million transactions a day in the next 2 years.

So they scaled out by running services in more than 1000 virtual machines.

![Horizontal Scaling](https://substackcdn.com/image/fetch/$s_!8Yrf!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fcf0fea95-300c-4a3e-bf43-152746c09204_1282x871.png)

Horizontal Scaling

Although they solved the scalability issue, it created new problems.

Here are some of them:

### 1\. Network Infrastructure

A request took more network hops to finish and it worsened latency.

Also it became expensive to maintain the network infrastructure.

### 2\. Maintainance Costs

Adding more servers increased their infrastructure complexity.

Besides the service deployment across every machine took more time.

And setting up autoscaling needed extra effort.

Also infrastructure management like monitoring became difficult.

### 3\. Resource Usage

They didn’t fully use the CPU of each server.

Put another way, the server throughput was low.

It resulted in resource wastage and extra costs.

---

## Actor Model

The code doesn’t take full advantage of the hardware unless it’s run concurrently.

Also they wanted to keep it simple and scalable.

So they moved to the actor model based on the Akka framework (Java).

*It allowed them to support a billion daily transactions with only 8 virtual machines.*

The **actor model** is a conceptual concurrent computation model.

And an actor is the fundamental unit of computation.

Here’s how the actor model offers extreme scalability:

### 1\. Resource Usage

An actor is an extremely lightweight object. It takes fewer resources than threads.

So it’s easy to create millions of actors if necessary.

The actor does an action when a message is received.

Yet the actor is decoupled from the source of the message.

![Threads Assigned to Actors With a Message to Process](https://substackcdn.com/image/fetch/$s_!zpR7!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F53cdccc0-6796-453a-9ade-13fac31815d0_1342x695.png)

Actors with Messages Are Assigned a Thread

A thread gets assigned to an actor when it must process a message.

While the thread is released after the message is processed and gets assigned to another actor.

The number of threads is proportional to the number of CPU cores.

Yet a small number of threads can handle a large number of concurrent actors.

Because a thread gets assigned to an actor only during its runtime.

### 2\. State Information

Actors don’t share memory and are isolated from each other.

Put another way, the state of an actor is private.

They communicate with each other through messages.

Messages are simple and immutable data structures that get sent over the network.

![Actors Sending Messages](https://substackcdn.com/image/fetch/$s_!eqTJ!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9ad3195c-73be-47ec-a14f-6c42ab6a646a_800x500.png)

Actors Communicating Through Messages

Each actor has a mailbox. It’s like a message queue.

Actors store messages in the mailbox until they get processed in a First-in First-out (**FIFO**) order.

Also actors allow the system to avoid extra network calls to a distributed cache or a database.

Because they store the local state in the application server.

![App Server Handling Requests Without Querying Database](https://substackcdn.com/image/fetch/$s_!4V0p!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5c35b985-b25f-4c69-8b80-827c0c518f57_966x605.png)

Application Server Handling Requests Without Querying Database

Put another way, a stateful application server improves performance. Because it caches data locally.

Besides PayPal uses [consistent hashing](https://newsletter.systemdesign.one/p/what-is-consistent-hashing) to route a customer to the same server.

### 3\. Concurrency

Many actors can run at the same time but each actor process messages sequentially.

![An Actor Processing Messages in Sequential Order](https://substackcdn.com/image/fetch/$s_!8o_1!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F09e53157-83a3-4029-b006-67f8e13c7c56_800x500.gif)

An Actor Process Messages in Sequential Order

Put another way, an actor can process only a single message at a time.

So they need 3 actors to process 3 messages in parallel.

Also actors work asynchronously. In other words, they don’t wait for another actor's response.

So the actor model makes concurrency easier.

Besides PayPal uses the functional programming style of Akka for scalability.

It prevents side effects and makes testing easier.

Also they use pluggable code pieces with functional programming for easy scalability.

The actors could run locally or remotely on another machine.

Yet it’s transparent to the system.

### 4\. Fault Tolerance

An actor can create more actors and also supervise them.

![Fault Tolerance in Actor Model](https://substackcdn.com/image/fetch/$s_!muTY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fdd12b797-6b82-4ab4-91bd-b5b61da530ee_2058x1327.png)

Fault Tolerance in Actor Model

The supervisor actor restarts the supervised actor if it fails. Also the message can be routed to another actor.

Besides errors propagate to the supervisor actor.

So graceful error handling can be done without code clutter.

---

The actor model is not a silver bullet to scalability.

It introduces a learning curve for the developers.

Also extra care should be taken to prevent race conditions and deadlocks.

The actor model allowed PayPal to handle extreme scale with fewer resources.

---

## References

- https://medium.com/paypal-tech/squbs-a-new-reactive-way-for-paypal-to-build-applications-127126bf684b
- https://en.wikipedia.org/wiki/PayPal
- https://akka.io/
- https://finematics.com/actor-model-explained/
- https://www.brianstorti.com/the-actor-model/