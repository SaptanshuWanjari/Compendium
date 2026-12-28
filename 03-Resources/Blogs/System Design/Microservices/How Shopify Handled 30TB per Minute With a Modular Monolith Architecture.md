---
title: How Shopify Handled 30TB per Minute With a Modular Monolith Architecture 
source: https://newsletter.systemdesign.one/p/modular-monolith
author:
  - "[[Neo Kim]]"
published: 2024-12-22
created: 2026-07-29
description: How Shopify Handled 30TB per Minute With a Modular Monolith Architecture
tags:
  - clippings
  - blogs/SystemDesign/Microservices
---
Once upon a time, 3 people decided to sell snowboarding equipment online.

And set up an e-commerce platform.

Yet their business model failed.

So they pivoted to create a software-as-a-service model with the e-commerce platform and called it Shopify.

Their growth rate was explosive.

But they wanted to keep it simple and reduce costs.

So they built Shopify using a classic monolith architecture in Ruby on Rails.

modular monolith

As time passed, they added features to scale the business.

Yet it increased the codebase complexity.

And became difficult to understand & maintain the code.

So they *considered* moving to a microservices architecture.

Although it’ll temporarily solve their issues, it might create newer problems.

Here are some of them:

#### 1\. Infrastructure Costs

Each microservice needs a separate deployment pipeline.

Besides [service discovery](https://systemdesign.one/what-is-service-discovery/) and [API gateway](https://www.redhat.com/en/topics/api/what-does-an-api-gateway-do) should be set up.

So it’ll increase the effort and costs.

#### 2\. System Reliability

There’s a risk of failure from an [unreliable network](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing).

Also security vulnerabilities must be updated in each microservice.

So it’ll increase the system complexity.

Onward.

---

## Modular Monolith

They wanted the benefits of monolith and microservices architecture.

But ditch the problems coming with it.

So they set up a modular monolith.

Here’s how:

### 1\. Design Principles

They designed each module around a specific business domain.

- It gave *high cohesion*.

Think of **cohesion** as grouping functionalities from a business area within a module. Put simply, related functionalities get stored in a specific module.

![High Cohesion and Low Coupling in Modules](https://substackcdn.com/image/fetch/$s_!CJzj!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7c038f8b-bbe0-4325-b335-8c6d60b92b8f_1200x630.png)

High Cohesion and Low Coupling of Modules

Also they created a *public interface* for each module and hid the internal logic & data behind it. It let them:

- Achieve *low coupling.*
- Understand the behavior of a module easily.
- Modify a module without breaking others.

Imagine **coupling** as a measure of dependency between 2 modules.

A module will always depend on something.

Yet dependencies must be minimized.

So they merged modules with many dependencies on each other. (It happens when domain boundaries aren’t set properly.)

They designed modules to communicate with each other via public API - function calls. And threw errors if anything got accessed outside the public API.

![Modularity vs Deployment Complexity in Architectural Patterns](https://substackcdn.com/image/fetch/$s_!YBT_!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F7ac1ba89-2064-4be8-bd88-2b58a3557b87_1200x630.png)

Modularity vs Deployment Complexity of Architectural Patterns

Each module can be deployed as a separate [process](https://en.wikipedia.org/wiki/Process_\(computing\)) for fault isolation.

Yet it’ll increase [data serialization](https://en.wikipedia.org/wiki/Serialization) costs and network overhead.

So they deploy every module within the same process.

And the best part?

### 2\. Code Organization

They organized code so each module contains a business domain. Put simply, each directory represents a specific business domain. For example, the code for orders and payments modules will be in separate directories.

![The Directory Structure of a Modular Monolith](https://substackcdn.com/image/fetch/$s_!RMOr!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff457adfd-9298-483a-8d64-1b07505d8c26_586x736.png)

The Directory Structure of a Modular Monolith

Also they set up separate database schemas for each module. And avoided transactions across them to avoid coupling & achieve data isolation.

### 3\. Benefits

A modular monolith is a better way to organize code than a classic monolith. Here are its benefits:

![A Modular Monolith Limits the Area of Code Change](https://substackcdn.com/image/fetch/$s_!HLHw!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ffe244d7f-e342-491d-acd5-1915727d3ef8_727x367.png)

A Modular Monolith Limits the Area of Code Change

- It’s easier to modify code as the area of code change is limited. (Compared to [layered architecture](https://www.baeldung.com/cs/layered-architecture) in a classic monolith.)
- Developer productivity is high because the codebase is easier to understand.
- There’s no network overhead because functional calls are enough. (Compared to microservices.)
- It’s easier to deploy because there’s only a single app.
- The infrastructure costs are low because there’s only a single codebase.

Besides a modular monolith makes the transition to microservices easier.