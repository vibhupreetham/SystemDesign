# System Design Interview Crash Course

> A beginner-friendly system design guide for interview preparation.

## Table of Contents

1. [What is System Design?](#1-what-is-system-design)
2. [Client-Server Architecture](#2-client-server-architecture)
3. [HTTP](#3-http)
4. [HTTPS](#4-https)
5. [DNS](#5-dns)
6. [Load Balancer](#6-load-balancer)
7. [Horizontal vs Vertical Scaling](#7-horizontal-vs-vertical-scaling)
8. [Stateless Servers](#8-stateless-servers)
9. [Databases](#9-databases)
10. [Database Indexing](#10-database-indexing)
11. [Database Replication](#11-database-replication)
12. [Database Sharding](#12-database-sharding)
13. [Caching](#13-caching)
14. [Cache Invalidation](#14-cache-invalidation)
15. [Cache-Aside](#15-cache-aside)
16. [Message Queues](#16-message-queues)
17. [Kafka](#17-kafka)
18. [CDN](#18-cdn)
19. [Rate Limiting](#19-rate-limiting)
20. [WebSockets](#20-websockets)
21. [Reverse Proxy](#21-reverse-proxy)
22. [CAP Theorem](#22-cap-theorem)
23. [Strong vs Eventual Consistency](#23-strong-vs-eventual-consistency)
24. [Latency vs Throughput](#24-latency-vs-throughput)
25. [Availability](#25-availability)
26. [Single Point of Failure](#26-single-point-of-failure)
27. [Fault Tolerance](#27-fault-tolerance)
28. [Retries](#28-retries)
29. [Circuit Breaker](#29-circuit-breaker)
30. [ACID Transactions](#30-acid-transactions)
31. [Idempotency](#31-idempotency)
32. [Stateless vs Stateful](#32-stateless-vs-stateful)
33. [Microservices](#33-microservices)
34. [Consistent Hashing](#34-consistent-hashing)
35. [Authentication vs Authorization](#35-authentication-vs-authorization)
36. [Observability](#36-observability)
37. [Design a URL Shortener](#37-design-a-url-shortener)
38. [Design WhatsApp](#38-design-whatsapp)
39. [Design Instagram](#39-design-instagram)
40. [Design YouTube](#40-design-youtube)
41. [Design Uber](#41-design-uber)
42. [Design Notification System](#42-design-notification-system)
43. [Design Payment System](#43-design-payment-system)
44. [Design E-commerce / Amazon](#44-design-e-commerce--amazon)
45. [Design a Rate Limiter](#45-design-a-rate-limiter)
46. [Design File Storage / Google Drive](#46-design-file-storage--google-drive)
47. [Design a Search Engine](#47-design-a-search-engine)
48. [Design Google Docs](#48-design-google-docs)
49. [Design Ticket Booking](#49-design-ticket-booking)
50. [Interview Follow-ups](#50-interview-follow-ups)
51. [System Design Answer Framework](#51-system-design-answer-framework)
52. [Mock Interview Question Bank](#52-mock-interview-question-bank)
53. [Final Cheat Sheet](#53-final-cheat-sheet)

---

# 1. What is System Design?

System design is the process of deciding how different components work together to build a reliable, scalable, performant software system.

For example, if an interviewer says:

> **"Design Amazon."**

They are not asking you to write Amazon's source code.

They want to know:

- Where does data go?
- How many servers are needed?
- How do servers communicate?
- How do users connect?
- How do we scale?
- What happens when something crashes?
- How do we make the system fast?
- How do we store millions or billions of records?

A basic system looks like:

```text
User
  |
  v
Internet
  |
  v
Load Balancer
  |
  +--------+--------+
  |        |        |
Server   Server   Server
  |        |        |
  +--------+--------+
           |
     +-----+-----+
     |           |
    Cache      Database
```

This is the basic mental model to keep throughout a system design interview.

---

# 2. Client-Server Architecture

There are generally two sides.

## Client

The thing making the request:

- Browser
- Mobile app
- React application

## Server

The system processing the request.

Example:

```text
Browser
   |
   | GET /users/123
   v
Backend
   |
   v
Database
```

## Interview Question

> What is client-server architecture?

### Model Answer

Client-server architecture is an architecture where a client sends requests to a server, and the server processes those requests and returns a response. The client is generally responsible for the user interface, while the server handles business logic, authentication, data processing, and communication with databases or other services.

## Follow-up

> What happens when I open a website?

Simplified flow:

```text
Browser
   ↓
DNS
   ↓
IP Address
   ↓
TCP connection
   ↓
TLS handshake
   ↓
HTTP request
   ↓
Load Balancer
   ↓
Backend Server
   ↓
Cache / Database
   ↓
HTTP Response
   ↓
Browser
```

---

# 3. HTTP

HTTP is the protocol used for communication between clients and servers.

Example:

```http
GET /users/123
```

Server:

```json
{
    "id": 123,
    "name": "Vibhu"
}
```

## Interview Question

> What is HTTP?

### Model Answer

HTTP is an application-layer protocol used for communication between clients and servers. It defines how requests and responses are structured, including methods such as GET, POST, PUT, PATCH and DELETE.

## Important HTTP Methods

| Method | Purpose |
|---|---|
| GET | Read data |
| POST | Create data |
| PUT | Replace/update resource |
| PATCH | Partially update |
| DELETE | Delete |

Examples:

```text
GET /users/10
```

means:

> Give me user 10.

```text
POST /users
```

means:

> Create a new user.

---

# 4. HTTPS

HTTP sends data without encryption.

HTTPS adds TLS encryption.

```text
HTTP
Client ─────────────── Server
       readable traffic
```

HTTPS:

```text
Client ═══════════════ Server
          encrypted
```

## Interview Question

> HTTP vs HTTPS?

### Model Answer

HTTP is an unencrypted application-layer protocol, while HTTPS is HTTP transmitted over TLS. HTTPS provides confidentiality, integrity, and server authentication, which prevents attackers from easily reading or modifying traffic in transit.

---

# 5. DNS

Imagine you type:

```text
google.com
```

Computers ultimately need an IP address to communicate.

DNS performs:

```text
google.com
     ↓
IP address
```

Think of:

> **DNS = Internet phonebook**

## Interview Question

> What happens when you enter google.com in the browser?

### Model Answer

First the browser checks whether it already knows the IP address through caches. If not, a DNS lookup is performed to resolve the domain to an IP address. The browser then establishes a connection with the server, performs a TLS handshake for HTTPS, sends an HTTP request, and receives the response.

---

# 6. Load Balancer

Suppose one server handles 10 users.

But now you have 10 million users.

One server is not enough.

Instead:

```text
                 Load Balancer
                /      |      \
               ↓       ↓       ↓
           Server 1 Server 2 Server 3
```

The load balancer distributes incoming traffic.

## Interview Question

> Why do we need a load balancer?

### Model Answer

A load balancer distributes incoming requests across multiple backend servers. This prevents a single server from becoming overloaded, improves availability, and allows us to scale horizontally by adding more servers.

## Example

Without load balancer:

```text
1000 requests
      ↓
   Server
```

With load balancer:

```text
             1000 requests
                   ↓
             Load Balancer
            /      |      \
           ↓       ↓       ↓
         333     333     334
       Server   Server   Server
```

## Follow-up

> What happens if one server crashes?

The load balancer performs health checks. It stops sending traffic to the unhealthy server and routes requests to healthy servers.

---

# 7. Horizontal vs Vertical Scaling

## Vertical Scaling

Make one machine stronger.

```text
4 CPU
8 GB RAM
    ↓
32 CPU
128 GB RAM
```

Problem: eventually hardware has a limit.

## Horizontal Scaling

Add more machines.

```text
Server 1
Server 2
Server 3
Server 4
```

Horizontal scaling is generally preferred for large distributed systems.

## Interview Question

> What is the difference between horizontal and vertical scaling?

### Model Answer

Vertical scaling means increasing the resources of an existing machine, such as CPU or RAM. Horizontal scaling means adding more machines and distributing the workload among them. Horizontal scaling is generally more suitable for large distributed systems because it provides better scalability and fault tolerance.

---

# 8. Stateless Servers

Suppose Server 1 stores:

```text
user = Vibhu
logged_in = true
```

Then the next request goes to Server 2.

Server 2 doesn't know anything about that state.

We want backend servers to be stateless whenever practical.

Instead:

```text
Server 1 ─┐
Server 2 ─┼──→ Redis / Database
Server 3 ─┘
```

All servers can access shared state.

## Interview Question

> Why should backend servers ideally be stateless?

### Model Answer

Stateless servers don't store user-specific session state locally, so any server can handle any request. This makes horizontal scaling and load balancing easier because requests don't need to be routed to a specific server.

---

# 9. Databases

Two major categories:

```text
SQL
NoSQL
```

## SQL

Examples:

- PostgreSQL
- MySQL
- Oracle

SQL databases generally provide:

- Structured schema
- Relationships
- Joins
- Transactions
- Strong consistency

Example:

```text
Users
Orders
Products
```

Relationships:

```text
User
 ↓
Orders
 ↓
Products
```

## NoSQL

Examples:

- MongoDB
- Cassandra
- DynamoDB

Useful when:

- Data is huge
- Schema is flexible
- Horizontal scaling is important
- Access patterns fit key-value/document models

## Interview Question

> SQL vs NoSQL?

### Model Answer

SQL databases use structured schemas and are strong when we need relationships, complex queries, and transactional guarantees. NoSQL databases typically provide more flexible schemas and can be easier to horizontally scale for certain access patterns. The choice depends on the application's data model, consistency requirements, query patterns, and scale.

### Important

Never say:

> "NoSQL is faster than SQL."

The correct answer is:

> It depends on the workload.

---

# 10. Database Indexing

Suppose:

```sql
SELECT *
FROM users
WHERE email = 'vibhu@gmail.com';
```

Imagine there are 1 billion rows.

Without an appropriate index, the database may need to examine many rows.

An index provides a faster lookup structure.

Think of a textbook:

```text
Without index:
Page 1
Page 2
Page 3
...
Page 500
```

With index:

```text
"System Design" → Page 420
```

## Interview Question

> What is a database index?

### Model Answer

A database index is a data structure that allows the database to locate rows more efficiently for certain queries, avoiding unnecessary scanning of the entire table.

## Follow-up

> Does indexing always improve performance?

No.

Indexes have costs:

- Extra storage
- Slower writes
- Index maintenance

---

# 11. Database Replication

Suppose:

```text
             Primary DB
             /        \
            ↓          ↓
       Replica 1    Replica 2
```

The primary handles writes.

Replicas can handle reads.

```text
WRITE
  ↓
Primary

READ
 ↓
Replica
```

This improves:

- Read scalability
- Availability

## Interview Question

> Why do we use database replication?

### Model Answer

Replication creates multiple copies of database data. It can improve read scalability by distributing read requests across replicas and can improve availability because another replica can potentially take over if the primary fails.

## Follow-up

> What problem does replication create?

**Replication lag.**

Example:

```text
Primary:
balance = 500

Replica:
balance = 400
```

The replica has not received the latest update yet.

This leads to the concept of consistency.

---

# 12. Database Sharding

Replication copies data.

Sharding splits data.

Suppose there are 1 billion users.

We can split:

```text
Shard 1 → users 1–250M
Shard 2 → users 250M–500M
Shard 3 → users 500M–750M
Shard 4 → users 750M–1B
```

Each database stores only part of the data.

## Interview Question

> Replication vs sharding?

### Model Answer

Replication creates multiple copies of the same data, mainly for availability and read scalability. Sharding partitions the data across multiple database nodes, primarily to scale storage and write/read capacity horizontally.

This distinction is extremely important.

---

# 13. Caching

Imagine your application receives 1 million requests and many requests ask for the same information.

Instead of:

```text
User
 ↓
Server
 ↓
Database
```

use:

```text
User
 ↓
Server
 ↓
Redis
 ↓
Database
```

Redis is commonly used as a cache.

## Cache Hit

```text
Request
 ↓
Redis
 ↓
FOUND
 ↓
Return
```

## Cache Miss

```text
Request
 ↓
Redis
 ↓
NOT FOUND
 ↓
Database
 ↓
Store in Redis
 ↓
Return
```

## Interview Question

> What is caching and why do we use it?

### Model Answer

Caching stores frequently accessed data in a faster storage layer so that future requests can be served without accessing the primary database. This reduces database load and improves latency.

---

# 14. Cache Invalidation

Suppose:

```text
Database:
price = ₹500

Redis:
price = ₹500
```

Database changes:

```text
price = ₹600
```

But Redis still says:

```text
₹500
```

Users see stale data.

This is a cache invalidation problem.

## Interview Question

> What is cache invalidation?

### Model Answer

Cache invalidation is the process of removing or updating stale cached data when the underlying source of truth changes.

---

# 15. Cache-Aside

A common caching strategy:

```text
Application
     ↓
   Cache
     ↓
   MISS
     ↓
 Database
     ↓
 Cache
```

## Interview Question

> How would you implement caching?

### Model Answer

I'd typically use a cache-aside strategy. The application first checks the cache. If the data exists, it returns it. If there is a cache miss, the application queries the database, returns the result, and populates the cache for future requests.

---

# 16. Message Queues

Suppose user signup requires:

```text
Create user
Send email
Send notification
Generate analytics
```

Don't necessarily make the user wait for every operation.

Instead:

```text
User
 ↓
Application
 ↓
Queue
 ↓
Response

Queue
 ↓
Workers
 ├── Email
 ├── Notification
 └── Analytics
```

Examples:

- Kafka
- RabbitMQ
- AWS SQS

## Interview Question

> Why do we use message queues?

### Model Answer

Message queues decouple services and allow asynchronous processing. They can absorb traffic spikes, prevent slow background operations from blocking user requests, and allow consumers to process tasks independently.

---

# 17. Kafka

Basic model:

```text
Producer
   ↓
 Topic
   ↓
Consumer
```

Example:

```text
Order Service
     ↓
Kafka
     ↓
 ┌───┴────┐
 ↓        ↓
Payment  Analytics
```

One event can be consumed by multiple services.

## Interview Question

> What is Kafka?

### Model Answer

Kafka is a distributed event streaming platform used to publish, store, and consume streams of events at high throughput. Producers publish events to topics, and consumers read those events independently.

---

# 18. CDN

Suppose you have a 1 GB video and millions of users.

You don't want everyone downloading it from your application server.

Instead:

```text
                Origin
                  |
        ┌─────────┼─────────┐
        ↓         ↓         ↓
      CDN       CDN       CDN
     India      USA      Europe
```

Users download content from nearby CDN nodes.

## Interview Question

> What is a CDN?

### Model Answer

A CDN is a geographically distributed network of servers that caches and serves content closer to users. It reduces latency and decreases load on origin servers, especially for static or large content such as images, videos, CSS, and JavaScript.

---

# 19. Rate Limiting

Imagine your API can handle:

```text
10,000 requests/sec
```

A user starts sending:

```text
1,000,000 requests/sec
```

Your service can collapse.

Rate limiting can enforce:

```text
100 requests/minute/user
```

## Interview Question

> How would you design a rate limiter?

Basic architecture:

```text
Request
   ↓
Rate Limiter
   ↓
Redis
   ↓
Allowed?
  / \
YES  NO
 |    |
API   429
```

### Model Answer

I could maintain request counters in Redis keyed by user or API key. The rate limiter checks the number of requests within a defined window and rejects requests exceeding the limit with HTTP 429.

Algorithms worth knowing:

- Token Bucket
- Sliding Window
- Leaky Bucket

---

# 20. WebSockets

Normal HTTP:

```text
Client → Server
Server → Response
```

WebSocket:

```text
Client ←────────→ Server
```

The connection remains open.

Useful for:

- Chat
- Live location
- Multiplayer games
- Live dashboards
- Stock prices

## Interview Question

> Why use WebSockets for chat?

### Model Answer

WebSockets provide a persistent, bidirectional connection between client and server, allowing the server to push messages to clients immediately without requiring repeated polling requests.

---

# 21. Reverse Proxy

Architecture:

```text
Client
  ↓
Nginx
  ↓
Backend
```

Nginx can:

- Route requests
- Terminate TLS
- Load balance
- Cache
- Enforce limits

## Interview Question

> What is a reverse proxy?

### Model Answer

A reverse proxy is a server that sits between clients and backend servers and forwards requests to appropriate backend services. It can provide routing, TLS termination, caching, load balancing, and security features.

---

# 22. CAP Theorem

CAP:

```text
C = Consistency
A = Availability
P = Partition Tolerance
```

### Consistency

All nodes see the same latest data.

### Availability

Every request receives a response.

### Partition Tolerance

System continues despite communication failure between nodes.

## Interview Question

> Explain CAP theorem.

### Model Answer

CAP theorem states that in a distributed system, when a network partition occurs, we cannot guarantee both strong consistency and availability simultaneously. We have to choose the appropriate tradeoff depending on the application's requirements.

---

# 23. Strong vs Eventual Consistency

Suppose:

```text
Primary DB
Replica DB
```

You update:

```text
name = Vibhu
```

but the replica hasn't received it yet.

### Strong Consistency

Read immediately → Vibhu.

### Eventual Consistency

Read immediately → potentially old value.

Eventually:

```text
Replica = Vibhu
```

## Interview Question

> When would you use eventual consistency?

Social media likes/views can often tolerate temporary stale data.

Financial transactions and bank balances generally require much stronger consistency guarantees.

---

# 24. Latency vs Throughput

### Latency

Time taken for one request.

```text
Request → 100 ms → Response
```

### Throughput

Number of requests processed per second.

```text
100,000 requests/sec
```

## Interview Question

> Difference between latency and throughput?

### Model Answer

Latency measures how long an individual request takes, while throughput measures how much work a system can process over a period of time, such as requests per second.

---

# 25. Availability

Common availability targets:

```text
99%
99.9%
99.99%
99.999%
```

Approximate downtime:

| Availability | Downtime / 30-day month |
|---|---:|
| 99% | ~7.2 hours |
| 99.9% | ~43.8 minutes |
| 99.99% | ~4.38 minutes |
| 99.999% | ~26 seconds |

## Interview Question

> What does 99.99% availability mean?

### Model Answer

It means the service aims to be operational for 99.99% of the expected service time, allowing roughly 4.4 minutes of downtime per 30-day month.

---

# 26. Single Point of Failure

Suppose:

```text
          Server
             |
             v
            DB ❌
```

Everything depends on one database.

The database is a **single point of failure**.

Instead:

```text
             DB
           /    \
          ↓      ↓
       Replica Replica
```

## Interview Question

> What is a single point of failure?

### Model Answer

A single point of failure is a component whose failure can cause the entire system or a critical part of it to become unavailable.

---

# 27. Fault Tolerance

A system is fault tolerant when it continues operating despite failures.

Example:

```text
Server A ❌

Load Balancer
     |
     +---- Server B
     |
     +---- Server C
```

## Interview Question

> How would you make a system fault tolerant?

Mention:

- Multiple servers
- Replication
- Health checks
- Failover
- Retries
- Queues
- Redundancy
- Monitoring

---

# 28. Retries

Suppose:

```text
Service A → Service B
```

B doesn't respond.

Retry:

```text
Attempt 1 ❌
Attempt 2 ❌
Attempt 3 ✅
```

Use **exponential backoff**:

```text
1 sec
2 sec
4 sec
8 sec
```

## Interview Question

> Why can retries be dangerous?

If a service is already overloaded:

```text
1000 requests
   ↓
all fail
   ↓
1000 retries
   ↓
more load
   ↓
more failures
```

This can create a **retry storm**.

---

# 29. Circuit Breaker

If Service B is down:

```text
A → B ❌
A → B ❌
A → B ❌
A → B ❌
```

Don't keep calling it.

Use:

```text
A
 ↓
Circuit Breaker
 ↓
B
```

The circuit opens and temporarily prevents requests.

## Interview Question

> What is a circuit breaker?

### Model Answer

A circuit breaker prevents repeated calls to a failing service. After failures exceed a threshold, it temporarily stops requests and later allows limited requests to determine whether the service has recovered.

---

# 30. ACID Transactions

## Atomicity

All operations happen or none happen.

Example:

```text
Transfer ₹100

A - ₹100
B + ₹100
```

Don't allow:

```text
A - ₹100
B + nothing
```

## Consistency

Database remains valid.

## Isolation

Concurrent transactions shouldn't improperly interfere.

## Durability

Committed data survives failures.

## Interview Question

> Explain ACID.

### Model Answer

Atomicity means a transaction is all-or-nothing. Consistency ensures valid state transitions. Isolation controls how concurrent transactions interact. Durability means committed data persists even after failures.

---

# 31. Idempotency

Very important for payment systems.

Suppose:

```text
POST /payment
₹100
```

Payment succeeds but the response gets lost.

Client retries.

Without idempotency:

```text
₹100 charged
₹100 charged again
```

With:

```text
Idempotency-Key: abc123
```

The server recognizes that the operation was already processed.

## Interview Question

> What is idempotency?

### Model Answer

Idempotency means that performing the same operation multiple times has the same final effect as performing it once. It is especially important for operations such as payments where network retries could otherwise cause duplicate transactions.

---

# 32. Stateless vs Stateful

## Stateful

Server remembers information locally.

```text
Server 1
  ↓
Session stored here
```

Problem when load balancing.

## Stateless

State stored externally:

```text
Server 1 ─┐
Server 2 ─┼──→ Redis
Server 3 ─┘
```

Any server can process the request.

---

# 33. Microservices

Instead of:

```text
             Monolith
 ┌──────────────────────────┐
 │ User                     │
 │ Order                    │
 │ Payment                  │
 │ Notification             │
 └──────────────────────────┘
```

we create:

```text
User Service
Order Service
Payment Service
Notification Service
```

## Interview Question

> What are microservices?

### Model Answer

Microservices architecture decomposes an application into independently deployable services, with each service typically owning a specific business capability.

## Follow-up

> Are microservices always better?

No.

They introduce:

- Network communication
- Operational complexity
- Distributed transactions
- Monitoring complexity
- Deployment complexity

For a small application, a monolith can be better.

---

# 34. Consistent Hashing

Suppose:

```text
Server A
Server B
Server C
```

We need to decide where a key goes.

Normal hashing:

```text
hash(key) % 3
```

Now add Server D:

```text
hash(key) % 4
```

A large number of keys may move.

Consistent hashing minimizes this redistribution.

## Interview Question

> Why is consistent hashing useful?

### Model Answer

Consistent hashing distributes keys across nodes while minimizing the number of keys that need to move when nodes are added or removed. This is useful for distributed caches and other horizontally scaled systems.

---

# 35. Authentication vs Authorization

### Authentication

> Who are you?

Example:

```text
Login
```

### Authorization

> What are you allowed to do?

Example:

```text
Normal user → view profile
Admin → delete users
```

## Interview Question

> Authentication vs authorization?

### Model Answer

Authentication verifies the identity of a user, while authorization determines what that authenticated user is allowed to access or perform.

---

# 36. Observability

A production system needs:

## Logs

```text
Payment failed
User = 123
```

## Metrics

```text
CPU = 70%
Latency = 120 ms
Error rate = 2%
```

## Traces

Track a request through services:

```text
API
 ↓ 10ms
Order Service
 ↓ 30ms
Payment Service
 ↓ 200ms
Database
```

## Interview Question

> How would you monitor a distributed system?

### Model Answer

I'd use centralized logs, metrics such as latency, throughput and error rate, distributed tracing for request flows, health checks, dashboards and alerting.

---

# 37. Design a URL Shortener

Interviewer:

> **Design a system like TinyURL.**

## Step 1 — Requirements

Assume:

```text
Long URL
   ↓
Short URL
```

Example:

```text
https://example.com/very/long/url
```

becomes:

```text
short.ly/aB72x
```

When a user visits:

```text
short.ly/aB72x
```

they should be redirected.

## Step 2 — APIs

```http
POST /shorten
```

Request:

```json
{
    "url": "https://example.com/..."
}
```

Response:

```json
{
    "shortUrl": "https://short.ly/aB72x"
}
```

Redirect:

```http
GET /aB72x
```

## Step 3 — Architecture

```text
Client
  |
  v
Load Balancer
  |
  v
Application Servers
  |
  +------> Redis
  |
  +------> Database
```

## Step 4 — Database

```text
URL_MAPPING

short_code | long_url | created_at
-------------------------------------
aB72x      | https... | ...
```

## Step 5 — Generate Short Code

Possible approaches:

### Hash

Hash the URL.

Problem: collisions are possible.

### ID-Based

Generate a unique numeric ID:

```text
1000001
```

Convert to Base62:

```text
aB72x
```

Base62 uses:

```text
a-z
A-Z
0-9
```

This gives compact IDs.

## Step 6 — Read Request

```text
short.ly/aB72x
      ↓
    Redis
      ↓
aB72x → original URL
```

If cache miss:

```text
Redis MISS
 ↓
Database
 ↓
Redis
 ↓
Redirect
```

### Follow-ups

**Why Redis?**

Because URL mappings are read frequently.

**What happens when Redis crashes?**

Read from the database.

**How do you scale?**

Add more application servers and use database replicas/sharding as needed.

---

# 38. Design WhatsApp

## Requirements

Users should:

- Send messages
- Receive messages
- See delivery status
- Receive messages while online
- Receive messages after reconnecting

## Architecture

```text
                Users
                  |
                  v
            Load Balancer
                  |
          +-------+-------+
          |       |       |
        Chat    Chat    Chat
       Server  Server  Server
          |
          v
      Message Queue
          |
          v
      Message DB
```

For real-time communication:

```text
User ←→ WebSocket ←→ Chat Server
```

## Sending Message

Suppose A sends B:

```text
A
 ↓
WebSocket
 ↓
Chat Server
 ↓
Message DB
 ↓
Message Queue
 ↓
B
```

If B is offline:

```text
Message DB
    ↓
stored
```

When B comes online:

```text
B connects
 ↓
Server checks pending messages
 ↓
Messages delivered
```

### Follow-up

**Why WebSockets?**

Chat requires real-time bidirectional communication.

**What if the chat server crashes?**

Use multiple chat servers and keep persistent state in shared external systems.

---

# 39. Design Instagram

Requirements:

- Signup/login
- Upload photo
- Follow users
- Feed
- Likes
- Comments

## Architecture

```text
                    Client
                      |
                Load Balancer
                      |
                API Servers
                 /    |    \
                ↓     ↓     ↓
             User   Post   Feed
            Service Service Service
                |      |
                ↓      ↓
               DB    Object Storage
                         |
                         ↓
                        CDN
```

## Why object storage?

Images/videos are large.

Don't store large binary files directly in ordinary database rows.

Instead:

```text
Metadata
   ↓
Database

Actual image
   ↓
Object Storage
   ↓
CDN
```

---

# 40. Instagram Feed

Suppose:

```text
Vibhu follows:
A
B
C
D
```

When Vibhu opens Instagram:

```text
Feed Service
 ↓
Get posts from followed users
 ↓
Rank
 ↓
Return
```

Two strategies:

## Fan-out on Read

Generate feed when user requests it.

## Fan-out on Write

When someone posts:

```text
Post
 ↓
Push into followers' feeds
```

### Interview Question

> Fan-out on read vs fan-out on write?

### Model Answer

Fan-out on write generates or updates follower feeds when a post is created, making reads faster but writes more expensive. Fan-out on read generates the feed when the user requests it, making writes cheaper but reads more expensive.

For users with millions of followers, a hybrid approach may be useful.

---

# 41. Design YouTube

Requirements:

- Upload videos
- Process videos
- Watch videos
- Search videos

## Architecture

```text
User
 ↓
API Server
 ↓
Object Storage
 ↓
Video Processing
 ↓
Transcoding
 ↓
CDN
 ↓
Viewer
```

## Why transcoding?

Users have different:

- Internet speeds
- Devices
- Resolutions

A video may be converted into:

```text
144p
360p
720p
1080p
4K
```

## Why CDN?

You don't want every viewer hitting your origin server.

```text
Origin
  |
  +---- CDN India
  +---- CDN USA
  +---- CDN Europe
```

---

# 42. Design Uber

This tests real-time systems.

Requirements:

```text
Rider
Driver
Location
Matching
Trip
Payment
```

## Architecture

```text
Rider App
    |
Driver App
    |
    v
Load Balancer
    |
    +--------+
    |        |
Trip      Location
Service   Service
    |        |
    +----+---+
         |
       Redis
         |
         DB
```

## Key Question

> How do you find nearby drivers?

Don't search all drivers if there are millions.

Use a geospatial data structure/index.

Example conceptually:

```text
+----+----+----+
|    | D1 |    |
+----+----+----+
| D2 | R  | D3 |
+----+----+----+
|    | D4 |    |
+----+----+----+
```

Find drivers within a geographic radius.

---

# 43. Design Notification System

Suppose your application sends:

- Email
- SMS
- Push notification

Architecture:

```text
Application
     |
     v
Notification Service
     |
     v
Kafka
  /  |  \
 ↓   ↓   ↓
Email SMS Push
Workers
```

## Why Kafka?

Notification sending doesn't have to block the main request.

```text
Order placed!
     ↓
Put notification event into Kafka
     ↓
Return success
```

Workers process it later.

---

# 44. Design Payment System

This is where idempotency becomes extremely important.

Suppose:

```text
User
 ↓
Payment Service
 ↓
Bank
```

Bank says:

```text
SUCCESS
```

But the network connection fails.

Client thinks:

```text
Payment failed
```

and retries.

Without idempotency:

```text
₹100
+
₹100
```

With idempotency:

```text
Request ID = abc123

First request:
abc123 → processed

Retry:
abc123 → already processed
```

## Interview Question

> How would you prevent duplicate payments?

### Model Answer

I'd use an idempotency key generated for each payment operation. The payment service would persist the key and its result, so retries with the same key return the original result rather than creating another transaction.

---

# 45. Design E-commerce / Amazon

Think in services:

```text
              API Gateway
                   |
      +------------+-------------+
      |            |             |
    User        Product        Search
   Service      Service       Service
                    |
               Inventory
                    |
                  Cart
                    |
                  Order
                    |
                 Payment
                    |
              Notification
```

## Critical Problem

Suppose only:

```text
1 iPhone
```

is available.

100 people click:

> Buy

simultaneously.

You must prevent:

```text
Stock = -99
```

Possible techniques:

- Database transactions
- Atomic updates
- Optimistic locking
- Pessimistic locking
- Inventory reservation

---

# 46. Design a Rate Limiter

Requirement:

```text
100 requests/minute/user
```

Architecture:

```text
             Request
                |
                v
          Rate Limiter
                |
                v
              Redis
                |
          +-----+-----+
          |           |
        Allow        Reject
          |           |
          v           v
         API          429
```

Redis keeps request counters.

---

# 47. Design File Storage / Google Drive

Don't put large files directly into SQL databases.

Architecture:

```text
                Client
                  |
                  v
              API Server
                /     \
               /       \
              ↓         ↓
         Metadata DB   Object Storage
                           |
                           ↓
                          CDN
```

Database:

```text
file_id
user_id
filename
size
storage_path
created_at
```

Object storage contains actual file bytes.

---

# 48. Design a Search Engine

Simplified architecture:

```text
Web pages
   ↓
Crawler
   ↓
Indexer
   ↓
Inverted Index
   ↓
Search Service
   ↓
User
```

## Inverted Index

Instead of:

```text
Document → words
```

store:

```text
word → documents
```

Example:

```text
python → Doc1, Doc4, Doc10
```

This makes searching efficient.

---

# 49. Design Google Docs

Requirements:

- Multiple users editing
- Real-time updates
- Persistence
- Conflict resolution

Architecture:

```text
Users
 ↓
WebSocket
 ↓
Collaboration Server
 ↓
Document State
 ↓
Database
```

The difficult part:

> Two users modify the same document simultaneously.

Technologies/algorithms such as:

- Operational Transformation
- CRDTs

can help solve collaborative editing conflicts.

---

# 50. Design Ticket Booking

Suppose:

```text
1 seat
100 users
```

All click:

> Book

Only one should succeed.

Architecture:

```text
User
 ↓
Booking Service
 ↓
Inventory
 ↓
Database
```

Need concurrency control.

Example:

```sql
UPDATE seats
SET status = 'BOOKED'
WHERE seat_id = 123
AND status = 'AVAILABLE';
```

Then check whether exactly one row was updated.

---

# 51. System Design Answer Framework

Whenever the interviewer says:

> Design X

use this process.

## Step 1 — Clarify Requirements

Ask:

- Who are the users?
- What operations are required?
- What is the traffic?
- What is the read/write ratio?
- Do we need strong consistency?
- What is the latency requirement?
- What availability is required?

## Step 2 — Estimate Scale

For example:

```text
10 million users
1 million requests/day
100 GB data
```

Perfect numbers aren't required. Reasonable assumptions are enough.

## Step 3 — API Design

Example:

```http
POST /shorten
GET /{shortCode}
```

## Step 4 — High-Level Architecture

Start simple:

```text
Client
 ↓
Load Balancer
 ↓
Application Servers
 ↓
Cache
 ↓
Database
```

Add components only when you can justify them.

## Step 5 — Database Design

Explain:

- Tables/collections
- Primary keys
- Indexes
- Relationships
- Partitioning if needed

## Step 6 — Scaling

Discuss:

- Horizontal scaling
- Load balancing
- Caching
- Database replicas
- Sharding
- CDN
- Message queues

## Step 7 — Failure Handling

Ask:

> What happens if this component crashes?

Discuss:

- Failover
- Replication
- Retries
- Circuit breakers
- Queues
- Backups
- Monitoring

## Step 8 — Security

Discuss:

- HTTPS
- Authentication
- Authorization
- Rate limiting
- Input validation
- Encryption

## Step 9 — Observability

Discuss:

- Logs
- Metrics
- Traces
- Health checks
- Alerts

---

# 52. Mock Interview Question Bank

## Fundamentals

1. What is system design?
2. What is client-server architecture?
3. What happens when you enter a URL in a browser?
4. What is HTTP?
5. HTTP vs HTTPS?
6. GET vs POST?
7. What is DNS?
8. What is a reverse proxy?
9. What is a load balancer?
10. Why do we need load balancing?

## Scaling

11. Horizontal vs vertical scaling?
12. What is stateless architecture?
13. What is a single point of failure?
14. What is fault tolerance?
15. How do you scale a backend?
16. How do you handle traffic spikes?
17. What is auto-scaling?

## Databases

18. SQL vs NoSQL?
19. What is an index?
20. What is replication?
21. What is sharding?
22. Replication vs sharding?
23. What is a partition key?
24. What is replication lag?
25. What is a transaction?
26. Explain ACID.
27. Strong vs eventual consistency?

## Caching

28. What is caching?
29. Why Redis?
30. Cache hit vs cache miss?
31. Cache invalidation?
32. Cache-aside?
33. What if Redis fails?
34. What if cached data becomes stale?

## Distributed Systems

35. What is Kafka?
36. What is a message queue?
37. Why asynchronous processing?
38. What is CAP theorem?
39. What is consistent hashing?
40. What is idempotency?
41. What is a circuit breaker?
42. Why exponential backoff?

## Performance

43. Latency vs throughput?
44. What is a CDN?
45. How would you reduce latency?
46. How would you increase throughput?

## Security

47. Authentication vs authorization?
48. How would you secure an API?
49. How would you prevent abuse?
50. How would you implement rate limiting?

---

# 53. Final Cheat Sheet

If you completely blank tomorrow, remember this:

```text
                         USERS
                           |
                           v
                          DNS
                           |
                           v
                    LOAD BALANCER
                           |
              +------------+------------+
              |            |            |
              v            v            v
           SERVER       SERVER       SERVER
              |            |            |
              +------------+------------+
                           |
              +------------+------------+
              |                         |
              v                         v
            REDIS                    DATABASE
              |                         |
              |                    +----+----+
              |                    |         |
              |                  PRIMARY   REPLICA
              |
              v
           CACHE

                           +
                           |
                           v
                        KAFKA
                       /     \
                      v       v
                   Worker   Worker

                           +
                           |
                           v
                          CDN
```

You do **not** need every system to have every box.

The interviewer cares about **why** you add each box.

---

# 54. Core Concepts to Memorize

```text
LOAD BALANCER
→ Distributes traffic

CACHE / REDIS
→ Makes frequent reads faster

DATABASE
→ Persistent storage

REPLICATION
→ Copies data

SHARDING
→ Splits data

KAFKA / QUEUE
→ Asynchronous communication / buffering

CDN
→ Serves content closer to users

REVERSE PROXY
→ Intermediary between clients and servers

HORIZONTAL SCALING
→ Add more machines

VERTICAL SCALING
→ Make a machine bigger

RATE LIMITING
→ Prevent excessive requests

CAP
→ Consistency vs availability during a network partition

WEB SOCKET
→ Real-time bidirectional communication

ACID
→ Reliable database transactions

IDEMPOTENCY
→ Repeated request has the same final effect

SPOF
→ Component whose failure can bring down a critical part of the system

FAULT TOLERANCE
→ System survives component failures

LATENCY
→ Time per request

THROUGHPUT
→ Requests per second
```

---

# 55. The Seven Systems to Practice Tonight

If you genuinely have zero system-design knowledge, don't attempt everything equally.

Master these first:

1. **URL Shortener**
2. **WhatsApp**
3. **Instagram**
4. **YouTube**
5. **Uber**
6. **Notification System**
7. **Payment System**

These seven expose you to:

```text
URL Shortener
→ APIs + Cache + Database + IDs

WhatsApp
→ WebSockets + Queues + Real-time systems

Instagram
→ Feed + Fan-out + Object storage + CDN

YouTube
→ Object storage + Transcoding + CDN

Uber
→ Geospatial search + Real-time location

Notification System
→ Kafka + Async processing + Workers

Payment System
→ Transactions + Idempotency + Consistency
```

---

# 56. The Most Important Interview Advice

You are **not expected to know the perfect architecture**.

A good system-design interview is a conversation.

If the interviewer asks:

> Why Redis?

Don't say:

> "Because Redis is used in scalable systems."

Say:

> "I'm using Redis because this is a read-heavy workload and the same data is requested frequently. Keeping frequently accessed data in memory reduces database load and lowers latency."

That's the difference between **memorizing system design** and **understanding system design**.

---

# Final Mental Model

Whenever you see a system design problem, think:

```text
Requirements
      ↓
Scale estimation
      ↓
API design
      ↓
High-level architecture
      ↓
Database
      ↓
Cache
      ↓
Scaling
      ↓
Consistency
      ↓
Failure handling
      ↓
Security
      ↓
Monitoring
```

And when you're stuck, ask yourself:

> **"What happens when this gets 10x bigger?"**

Then:

> **"What happens if this component fails?"**

Those two questions will take you surprisingly far in a system design interview.
