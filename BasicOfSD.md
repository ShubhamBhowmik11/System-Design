Increasing Lantency
i. caching
ii. CDN
iii. Upgrade your system


Throughput
Throughput means how much data (or work) is successfully processed or transferred in a given amount of time.
Improving Throughput
 i. caching
ii. CDN
iii. Upgrade your system
iv. Load Balancing
v. Distributed  System

Availability
The ability of a system to remain operational and accessible when required for use.

How to increase the availability
i. replication
ii. Distributed System
iii. Redundancy

 
In system design, Redundancy means:

Adding extra components (servers, databases, network paths, etc.) so that if one fails, another can take over and keep the system running.


Consistency
Factors Improving consistency
Improving Network Bandwidth.
stop  the read when server is updating.
Replication based on distance aware Strategies.

Type of consistency
Strong Consistency → Every read returns the latest write (system always shows up-to-date data).

Eventual Consistency → All replicas converge to the same value eventually, but reads may see stale data temporarily.

Weak Consistency → System does not guarantee that subsequent reads will return the latest write (best-effort consistency).

CAP Theorem
A distributed system can only achieve two out of the three at the same time:

CA (Consistency + Availability) → Not possible if there’s a partition.

CP (Consistency + Partition Tolerance) → System sacrifices availability during failures.

AP (Availability + Partition Tolerance) → System sacrifices strict consistency (eventual consistency instead).

🔹 Examples

CP Systems: HBase, MongoDB (when using strong consistency mode).

AP Systems: Cassandra, DynamoDB.

CA Systems: Traditional relational databases (but only when no partitioning occurs).

✅ Simple Analogy:
Imagine a banking system spread across cities:

If network breaks (Partition), you must choose between:

Always showing the latest balance (Consistency).

Always allowing withdrawals (Availability).


What is Lamport Logical Clock?

Lamport Logical Clock is an algorithm used in distributed systems to order events when there is no global clock.
It helps answer:
👉 “Which event happened before another, even if they occurred on different machines?”

🔹 Key Idea

Each process maintains a logical clock (an integer).

Events (send, receive, internal) are assigned timestamps.

Ordering is based on these timestamps to capture the “happens-before” relation (→).

🔹 Rules of Lamport Clock

Increment Rule:
Before executing any event at a process, increment its clock by 1.

LC = LC + 1


Send Rule:
When a process sends a message, attach its current clock value with the message.

send(message, LC)


Receive Rule:
When a process receives a message:

Set its clock to the maximum of (its own clock, received clock) + 1

LC = max(LC, received_LC) + 1

Load Balancer
A load balancer acts as a traffic manager, ensuring efficiency, availability, security, and scalability for applications.


🔹 Static Algorithms (simple, don’t adapt to server load)

Round Robin

Requests are distributed sequentially: Server1 → Server2 → Server3 → … and repeat.

Example: First client goes to Server1, next client to Server2.

Weighted Round Robin

Similar to Round Robin, but servers get different weights based on capacity.

Example: If Server1 is powerful, it may handle 2 requests for every 1 request of Server2.

IP Hash

Uses a hash of the client’s IP address to always map that client to the same server.

Useful for session persistence.

🔹 Dynamic Algorithms (adapt to server performance/load)

Least Connections

New request goes to the server with the fewest active connections.

Best when requests vary in length.

Weighted Least Connections

Like Least Connections, but considers server weights (capacity).

Least Response Time

Sends traffic to the server with the lowest response time and least active connections.

Resource-Based (Custom)

Uses real-time server metrics (CPU, RAM, network load) to decide.

🔹 Advanced / Global

Geolocation-Based

Routes clients to the nearest data center for lower latency.

Random Choice

Randomly picks a server (sometimes combined with weights).


Cache Eviction 

LRU (Least Recently Used)

Evict the item that was used the longest time ago.

Example: If pages A, B, C are in cache, and B was last accessed a long time ago, remove B.

LFU (Least Frequently Used)

Evict the item that is used least often.

Example: If A accessed 10 times, B 2 times, remove B.

FIFO (First In, First Out)

Evict the item that entered the cache first.

Simple but doesn’t consider usage.

Random Replacement

Remove a random item when cache is full.

Easy but not very efficient.

MRU (Most Recently Used)

Evict the item that was most recently used.

Rarely used, sometimes useful for specific patterns.


File based storage system
it is database management system where data are store in form of file

Challenges of File based storage system
- poor security
- low access speed
- data redundancy


Nosql
nosql databases are cassandra,redis,mongodb,graphdb.

🔹 1. Cassandra

Type: Wide-column NoSQL database (distributed).

Best For: Handling huge volumes of data across multiple machines.

Key Features:

High availability, no single point of failure.

Scales horizontally easily.

Query language: CQL (Cassandra Query Language).

Use Cases: Banking, IoT, recommendation engines, real-time analytics.

🔹 2. Redis

Type: In-memory key-value store (NoSQL).

Best For: Extremely fast read/write operations.

Key Features:

Stores data in RAM → ultra-fast.

Supports caching, pub/sub, streams.

Data structures: strings, lists, sets, hashes, bitmaps, etc.

Use Cases: Cache, session storage, leaderboards, real-time chat apps.

🔹 3. MongoDB

Type: Document-oriented NoSQL database.

Best For: Flexible schema, JSON-like data storage.

Key Features:

Stores data in BSON (binary JSON).

Great for semi-structured data.

Easy to scale horizontally.

Use Cases: Web applications, content management, product catalogs, IoT apps.

🔹 4. GraphDB (e.g., Neo4j)

Type: Graph database (NoSQL).

Best For: Data with complex relationships.

Key Features:

Stores data as nodes (entities) and edges (relationships).

Fast traversal of relationships.

Query language: Cypher (Neo4j).

Use Cases: Social networks, fraud detection, recommendation systems, knowledge graphs.


 Polyglot Persistence
 when you not able to achived  database according to your requirement for you project , then you will be use hybrid database like cassendra,mongodb,redis,grappdb.

   Normalization 
   put data into differnet table to reduce data redundancy.

   Denormalization
  It is a process where combine multiple table into one.It is a reciprocal process of normalization.


Benefits of denormalization
i. Fasster data read operations.
ii. Management convenience.
iii. High data availability.
iv. Reduces the number of network calls to fetch data from multiple places.

Challenges of Denormalization
i. Redundant data -> wastage of memory.
ii. It increases the complexity.
iii. It will cause cause slow write operations since we will need to write multiple places due to redundancy.

1. Synchronous Communication

👉 Sender and receiver interact at the same time.

The sender waits until the receiver processes/responds.

Tightly coupled (both must be available at the same time).

✅ Examples:

Phone call (both people must talk at the same time).

Request–Response model in networking (e.g., HTTP request).

Function call in programming (caller waits until function returns).

📌 Pros:

Simple to implement.

Immediate feedback.

📌 Cons:

Slower overall (sender waits).

Requires both parties online/available at once.

🔹 2. Asynchronous Communication

👉 Sender and receiver do not interact at the same time.

Sender sends a message and does not wait.

Receiver processes it later.

Loosely coupled (they don’t need to be active simultaneously).

✅ Examples:

Email, WhatsApp message (receiver can read later).

Message queues (Kafka, RabbitMQ).

JavaScript async/await or callbacks.

📌 Pros:

Faster overall (sender doesn’t wait).

Scales better (used in distributed systems).

📌 Cons:

More complex to implement.

No immediate response (harder for real-time needs).

Web Server
it is tool which help to up and running the application