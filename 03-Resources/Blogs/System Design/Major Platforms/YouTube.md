---
title: "System Design Interview: Design YouTube"
source: https://newsletter.systemdesign.one/p/youtube-system-design
author:
  - "[[Neo Kim]]"
published: 2026-01-29
created: 2026-08-08
description: "System Design Interview: Design YouTube"
tags:
  - clippings
  - blogs/SystemDesign/MajorPlatforms
---

Building a video-sharing platform like YouTube is a ‘classic’ system design interview question.

YouTube processes over 500 hours of content that is uploaded every minute and serves billions of video streams daily.

Unlike static file-sharing services, YouTube transforms every upload into dozens of optimized formats, enabling smooth playback across devices from smartphones to 4K TVs, even on slow networks.

![](https://substackcdn.com/image/fetch/$s_!yV6M!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbb8821fe-c710-467a-9427-763a4769aee2_1200x630.png)

Here are some core challenges that make YouTube interesting from a system design perspective:

- Scale: Exabyte-level storage with millions of concurrent viewers
- Global reach: Low latency for users worldwide
- Adaptive delivery: Automatic quality adjustment for varying network conditions
- Processing complexity: Each upload becomes 6+ resolutions × hundreds of segments
- Read-heavy traffic: This demands aggressive caching

Similar architectural patterns appear in platforms such as Netflix, Twitch, and TikTok, as well as in any platform that serves video at scale.

Let’s learn how to design YouTube during a system design interview:

## Questions to Ask the Interviewer

- Candidate: What scale are we designing for?
- Interviewer: 1 million uploads per day, 100 million DAU
- Why it matters: Scale drives sharding, partitioning, and caching
- Interview insight: You show you understand capacity planning

\===

- Candidate: What’s the read-to-write ratio?
- Interviewer*:* About 100 views for every 1 upload
- Why this matters: It’s a read-heavy system, so the design favors streaming
- Interview insight: You show awareness of workload patterns

\===

- Candidate: What’s the maximum video file size?
- Interviewer*:* 256 GB
- Why this matters: Forces you to use multipart uploads and chunking
- Interview insight: You consider edge cases

\===

- Candidate: What video formats and resolutions do we support?
- Interviewer*:* MP4, AVI, MOV, and from 240p to 4K
- Why this matters: Needs a strong transcoding pipeline with many output renditions
- Interview insight: Shows attention to real-world constraints

\===

- Candidate: What’s the target latency for streaming?
- Interviewer: First frame in under 500ms
- Why this matters: Requires CDN and adaptive streaming
- Interview insight: You focus on user experience

\===

- Candidate: What’s acceptable for upload processing time?
- Interviewer: Around 10 to 30 minutes
- Why this matters: Processing can be asynchronous
- Interview insight: You understand eventual consistency

\===

- Candidate: Is eventual consistency fine for new uploads?
- Interviewer: Yes, a short delay is acceptable
- Why this matters: Availability over strict immediacy
- Interview insight: You show CAP theorem reasoning

\===

- Candidate: What’s our uptime target?
- Interviewer*:* 99.9%
- Why this matters: Need redundancy and failover
- Interview insight: You think about reliability

\===

- Candidate: Do we support livestreaming?
- Interviewer*:* For this interview, focus on uploads
- Why this matters:Keeps scope controlled
- Interview insight:You avoid feature creep

Onward.

---

## System Requirements

The design must address a massive scale and specific constraints:

### Functional Requirements

**Upload Videos**

- Users upload from web and mobile clients
- System accepts files up to 256 GB
- Resume interrupted uploads without data loss
- Store raw media for the transcoding pipeline

**Stream Videos**

- Smooth playback across regions and devices
- Quality adjusts automatically to network speed (adaptive bitrate)
- First frame appears in under 500ms
- Stability in different connection types

**Search Videos**

- Discover content by querying titles and descriptions
- Return results in manageable chunks (pagination)
- Support high-cardinality searches (millions of videos)

### Non-Functional Requirements

**Availability**

- Service must remain available during failures
- New uploads don’t need instant visibility (eventual consistency is okay)

**Scalability**

- Support 1 million uploads/day
- Handle 100 million daily active users

**Large File Support**

- Multipart upload with chunk-level retries
- Resume capability for interrupted uploads
- Efficient storage and processing of massive files
- No progress loss on network failures

**Low Latency Streaming**

- First frame must appear in under 500ms
- Video playback must adapt to varying network speeds
- Buffering should be minimal during normal network conditions

**Low Bandwidth Usage**

- Automatic quality adjustment for slow networks
- Smaller segment sizes for stable playback
- Bandwidth optimization for developing regions

Let’s keep going!

---

## API Design

**API Type:** REST (Representational State Transfer).

**Why:** REST is the industry standard for public-facing web services, offering scalability and ease of integration for web and mobile clients.

### API Optimizations

**Pre-Signed URLs** **(Bypass the App Server)**

Instead of uploading videos through your API servers, clients receive a temporary, signed S3 URL. This prevents your application servers from becoming the bottleneck. And users upload directly to blob storage.

**Pagination**

The search and comments endpoints return results in chunks via cursor-based pagination. This prevents massive queries from locking down the database.

The client interacts with the system via a RESTful API.

> The design follows a strict philosophy: application servers handle lightweight metadata, while heavy video data is offloaded directly to cloud storage and CDNs.

### 1\. Upload Initiation

**Endpoint:** `POST /v1/videos`

**Description:** The server reserves a video ID and returns a pre-signed URL, a temporary link that allows the client to upload directly to S3 without touching the app server.

**Sample Request:**

![](https://substackcdn.com/image/fetch/$s_!RCW9!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F5119c511-2be3-46f0-92cf-a03dd99a0e25_505x462.png)

**Sample Response:**

![](https://substackcdn.com/image/fetch/$s_!KCFt!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff19922f2-bc42-4a60-9f82-b5a9703699f3_871x312.png)

The application server is almost untouched… Bandwidth goes directly to blob storage.

### 2\. Stream Video

**Endpoint:** `GET /v1/videos/{video_id}`

**Description:** When a user requests to watch a video, this endpoint returns the video’s metadata and the manifest file URL. The client uses this to begin adaptive bitrate streaming (ABR) from the CDN.

**Sample Request:**

![](https://substackcdn.com/image/fetch/$s_!QtRs!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fc5636da1-f60b-4dbd-bf31-83cf84116c87_505x233.png)

**Sample Response:**

![](https://substackcdn.com/image/fetch/$s_!FIxu!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Fbd019c4b-df93-4af0-b9ec-1f0f8e84477b_758x371.png)

Manifest file tells the client which video segments and resolutions are available. The CDN handles the actual streaming.

### 3\. Update Watch Progress

**Endpoint:** `POST /v1/progress/{video_id}`

**Description:** This endpoint tracks the user’s playback position. It’s designed for massive scale (handling millions of writes/second) and prioritizes speed over immediate consistency.

**Sample Request:**

![](https://substackcdn.com/image/fetch/$s_!IH3P!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F3384d6ec-aa56-4940-92be-0cc6e7b0e235_505x391.png)

**Sample Response:**

![](https://substackcdn.com/image/fetch/$s_!dBXO!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2Ff4532689-9c5e-4acc-b172-11a52de991b8_339x253.png)

This endpoint alone handles millions of writes/second. It can’t afford latency. So fire the request; don’t wait for confirmation. Then store in a high-throughput database like DynamoDB.

### 4\. Search

**Endpoint:** `GET /v1/search`

**Description:** Queries the search index to find videos matching a user’s query. This endpoint relies heavily on pagination to return results in manageable chunks.

**Sample Request:**

![](https://substackcdn.com/image/fetch/$s_!l-23!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F2eadcf56-43af-490f-8c0d-e5b05df0c257_915x312.png)

Cursor-based pagination prevents massive queries. Each page contains a `next_cursor` token, allowing the client to fetch the next batch without re-querying the entire dataset.

**Sample Response:**

![](https://substackcdn.com/image/fetch/$s_!nXZQ!,w_1456,c_limit,f_webp,q_auto:good,fl_progressive:steep/https%3A%2F%2Fsubstack-post-media.s3.amazonaws.com%2Fpublic%2Fimages%2F6c7fb603-d4af-4598-b296-7eee0e8b0313_837x391.png)

Cursor-based pagination is more scalable than offset-based pagination. It prevents the “skip 10 million rows” problem.

Ready for the best part?