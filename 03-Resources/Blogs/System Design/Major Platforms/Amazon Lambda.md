---
title: How Amazon Lambda Works 
source: https://newsletter.systemdesign.one/p/how-does-aws-lambda-work
author:
  - "[[Neo Kim]]"
published: 2024-09-03
created: 2026-08-08
description: How Amazon Lambda Works
tags:
  - clippings
  - blogs/SystemDesign/MajorPlatforms
---
### #55: Break Into Amazon Engineering (6 Minutes)

Get my system design playbook for FREE on newsletter signup:

---

How to scale an app on the cloud without worrying about server management?

Simply use a serverless computing service such as AWS Lambda.

- *[Share this post](https://newsletter.systemdesign.one/p/how-does-aws-lambda-work/?action=share) & I'll send you some rewards for the referrals.*

*This post outlines the internal architecture of AWS Lambda. You will find references at the bottom of this page if you want to go deeper.*

*Note: This post is based on my research and may differ from real-world implementation.*

Once upon a time, there was a 2-person startup.

They had a customer with a massive following on social networks.

![How Does AWS Lambda Work](https://substackcdn.com/image/fetch/$s_!67Uu!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9c081b90-0dc7-471a-9aa0-589fe2361c23_1200x630.gif)

How Does AWS Lambda Work

And they were given an impossible task - build an extremely scalable app in 23 days.

Yet they were only good at mobile app development and business skills.

So they set up the infrastructure on the cloud.

Although it temporarily solved their scalability issues, there were newer problems.

Here are some of them:

#### 1\. Cost Efficiency

They should pay for each provisioned virtual machine (**VM**) even if unused.

And scaling down VM instances needs extra effort with the setup of autoscaling groups.

#### 2\. Server Management

The operating system should be updated monthly and server configuration must be managed.

But they didn’t have the time for it.

#### 3\. Infrastructure Scalability

The network traffic management becomes complex as the app scales.

And proper capacity planning is needed for performance.

But they didn’t know how to do it.

---

They wanted to ditch distributed systems problems.

And focus only on mobile app development. So they moved to AWS Lambda (**serverless**). It lets them scale the backend quickly based on the traffic.

And there’s no need to provision or manage servers.

Instead provide the code as a zip file or a [container](https://circleci.com/blog/docker-image-vs-container/) image and it’ll run as an event when things happen.

Yet abstracting server management in Lambda is a difficult problem.

So the brilliant engineers at Amazon used simple ideas to solve it.

---

## How Does AWS Lambda Work

Here’s how:

### 1\. Scalability

They run Lambda functions on a server called the **worker**.

![How a Lambda Function Code Is Executed](https://substackcdn.com/image/fetch/$s_!hJCk!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc0638ae1-2a22-4867-91f6-6fa8b25e488b_1008x226.png)

How a Lambda Function Is Executed

- And use **microservices** **architecture** tocreate the Lambda service.
- While the **invoke service** forwards theLambda request to the worker. And returns the result to the caller.

They run Lambda functions across many workers for scalability. (Also across different [availability zones](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html) for high availability.)

![Tracking the Status of a Worker](https://substackcdn.com/image/fetch/$s_!xE5p!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fe42cd644-dd9c-402e-ac86-4091a5fddc24_1194x381.png)

Tracking the Status of a Worker

While the **assignment service** tracks workers executing a specific Lambda function. (It runs in the leader-follower pattern.)

Also it lets them:

- Check if a worker is ready for another Lambda invocation
- Mark a worker as unavailable if an error occurs during the server startup

Yet it’s important to track the workers running a specific Lambda function in a *fault-tolerant* way.

Otherwise the workers will get orphaned during failures. And waste resources by creating new workers. So they store the worker metadata in an external **journal log**.

It lets them:

- Perform a quick failover if the assignment service (leader) fails
- Become resilient against host and network failures
- Track workers running a specific Lambda function

In simple words, the journal log stores worker metadata durably.

And the assignment service (leader) writes to the journal log while followers read from it.

### 2\. Performance

They use AWS [EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html) as the worker.

![A Microvm Running on a Worker](https://substackcdn.com/image/fetch/$s_!pMOA!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F71b7fc8b-517c-47da-8828-7651c84d965a_628x702.png)

A microVM Running on a Worker

And it's necessary to isolate each customer's Lambda functions.

Yet having separate workers for each customer will result in resource wastage.

- So they use lightweight virtual machines called **microVMs**.
- And a virtual machine manager called **[Firecracker](https://firecracker-microvm.github.io/)**.
- It lets them scale down while providing tenant-level isolation.

Put simply, Firecracker runs many microVMs on a single worker.

![How a Worker Is Set Up](https://substackcdn.com/image/fetch/$s_!vZKb!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9274c7aa-2e34-49b6-af0c-1ff691f431c8_1242x226.png)

How a Worker Is Set Up

Besides they use the **placement service** toset up a new worker.

Also it lets them:

- Lease workers for a specific period
- Monitor the health of workers
- Scale workers based on traffic

The worker then downloads the Lambda function code and initializes it.

### 3\. Latency

99% of requests get handled by an existing microVM.

![Warm Start vs Cold Start](https://substackcdn.com/image/fetch/$s_!Niw1!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F1f9c9fe2-c7ed-462e-bdae-c84fadf0fa49_777x519.png)

Warm Start vs Cold Start

And the reuse of an existing microVM by a Lambda function is called **warm start**. It allows quick processing of a request.

But occasionally microVMs run out of capacity and new microVMs must be set up.

The creation of a new microVM to handle a request is called **cold start**.

![Steps Involved in a Cold Start](https://substackcdn.com/image/fetch/$s_!8qko!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F0786213c-5438-4eaf-951d-80f445bc76e2_1045x288.png)

Steps Involved in a Cold Start

Yet a cold start takes extra time before it can serve requests because:

- microVM must be launched
- code should be initialized

![A microVM Snapshot](https://substackcdn.com/image/fetch/$s_!0DmI!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5a026789-2a6e-40cb-8c68-0479af909871_755x206.png)

A microVM Snapshot

So they create a microVM **snapshot** and restore it when a cold start occurs.

![Steps Involved in Resuming a Microvm Snapshot](https://substackcdn.com/image/fetch/$s_!0bko!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F424b2bec-bcf4-457b-a6cc-0d6d4d2d8dfc_1978x296.png)

Steps Involved in Resuming a microVM Snapshot

In other words, an actual running microVM gets delivered to the worker instead of the code.

It reduces the cold start latency by 90%.

![When Does a Container Image Become Ready to Serve Requests?](https://substackcdn.com/image/fetch/$s_!4lBB!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F36d8c0b4-c713-4926-bb6e-c5e86a7969d2_731x516.png)

When Does a Container Image Become Ready to Serve Requests?

They allow container images (with code) for Lambda.

Yet only a subset of the container's image is needed to start serving requests. (Proof: [slacker white paper](https://www.usenix.org/system/files/conference/fast16/fast16-papers-harter.pdf).)

So they create chunks from the container's image, and it could be stored & accessed at low granularity. Then download only the subset of the container image needed to serve requests. Put simply, the container is **lazy-loaded**.

Thus reducing latency and bandwidth usage.

Besides a container image consists of layers. So they find the shared data between the layers for optimal delivery.

---

### TL;DR

![High-Level Architecture of AWS Lambda](https://substackcdn.com/image/fetch/$s_!JdlY!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F9f89248d-c280-402f-9b5e-3e4cb7323c1d_1882x326.png)

High-Level Architecture of AWS Lambda

- Invoke service: route requests
- Assignment service: tracks workers running a specific Lambda function
- Worker: servers running Lambda function

This case study shows fundamentals haven’t changed much over time.

While AWS Lambda handles more than *10* *trillion* requests a month.

---

If you find this newsletter valuable, share it with a friend, and subscribe if you haven’t already. There are [group discounts](http://newsletter.systemdesign.one/subscribe?group=true), [gift options](http://newsletter.systemdesign.one/subscribe?gift=true), and [referral rewards](https://newsletter.systemdesign.one/leaderboard) available.

---

![Author Neo Kim; System design case studies](https://substackcdn.com/image/fetch/$s_!bEFk!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F8f94ab8c-0d67-4775-992e-05e09ab710db_320x320.png)

Follow me on LinkedIn | YouTube Threads Twitter Instagram

---

Thank you for supporting this newsletter. Consider sharing this post with your friends and get rewards. Y’all are the best.

![system design newsletter](https://substackcdn.com/image/fetch/$s_!6oWl!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2e739087-a910-4643-be36-997b6dd5b4af_800x500.png)

system design newsletter

---