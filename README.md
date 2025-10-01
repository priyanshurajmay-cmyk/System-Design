# System Design Notes

## 1. Core Principles

* **Top-Down Design**: Break a complex problem into smaller, manageable modules.
* **Identify Trade-offs**: Understand that no solution is perfect. Analyze the impact of design choices based on system constraints and use cases.
* **Scope the Problem**: Ask clarifying questions to understand the interviewer's intentions and define the functional requirements and constraints.
* **Address Bottlenecks**: Proactively find and solve potential performance bottlenecks in the design.

### Key Concepts
A strong system design foundation includes understanding the following topics:
* Load Balancing
* Caching
* Databases (SQL vs. NoSQL)
* CAP Theorem
* Data Partitioning (Sharding)
* Indexes
* Replication & Redundancy
* Proxies
* Queues
* Consistent Hashing

---

## 2. Load Balancing

Load balancing distributes incoming network traffic across multiple servers to ensure no single server becomes overwhelmed. This improves responsiveness and availability.

### Distribution Methods
* **Round Robin**: Requests are distributed sequentially across the group of servers.
* **Random**: Each server is selected randomly.
* **Weighted Random**: Servers with higher capacity (e.g., more CPU or memory) receive a larger proportion of the traffic.

### Types of Load Balancers

* **Smart Clients**: A client-side load balancing approach where the client itself maintains a list of service hosts and intelligently distributes requests among them. It can detect and avoid unresponsive hosts. This is an attractive solution for smaller-scale systems.

* **Hardware Load Balancers**: Dedicated, high-performance hardware devices (e.g., Citrix NetScaler). They are expensive and can be complex to configure but offer excellent performance. Large companies often use them as the primary entry point for user traffic.

* **Software Load Balancers**: Applications that provide load-balancing services (e.g., HAProxy, NGINX). They offer a flexible and cost-effective hybrid approach. They can run on a dedicated server (acting as a proxy) or directly on a client machine.

---

## 3. Databases: SQL vs. NoSQL

### SQL (Relational Databases)
* **Structure**: Data is organized into tables with rows and columns.
* **Schema**: A predefined, fixed schema is required before data is inserted.
* **Scalability**: Typically scales **vertically** (increasing the power of a single server, e.g., adding more CPU or RAM).
* **Reliability**: Adheres to **ACID** properties (Atomicity, Consistency, Isolation, Durability), which guarantees transaction reliability.
* **Examples**: MySQL, PostgreSQL, MS SQL Server, Oracle.

**When to use SQL:**
1.  **ACID compliance is essential**, such as in e-commerce or financial applications.
2.  Your **data is structured and unchanging**.

### NoSQL (Non-Relational Databases)
* **Structure**: Can be unstructured or semi-structured.
* **Schema**: Dynamic schema, allowing data to be stored without a predefined structure.
* **Scalability**: Typically scales **horizontally** (distributing the load across multiple servers).
* **Reliability**: Generally favors performance and scalability over strict ACID compliance.
* **Examples**: MongoDB, Cassandra, Redis, Neo4j.

**When to use NoSQL:**
1.  You need to store **large volumes of data with little or no structure**.
2.  You want to leverage **cloud computing and storage** for horizontal scaling.
3.  You are using **rapid/agile development** with frequent changes to the data model.

### NoSQL Database Types
* **Key-Value Store**: Data is stored as a simple key-value pair. (e.g., Redis, Dynamo)
* **Document DB**: Data is stored in documents (e.g., JSON, BSON) which are grouped into collections. (e.g., MongoDB, CouchDB)
* **Wide-Column DB**: Data is stored in column families rather than tables. Rows can have different numbers of columns. Optimized for queries over large datasets. (e.g., Cassandra, HBase)
* **Graph DB**: Data is represented as nodes and edges, ideal for exploring relationships between entities. (e.g., Neo4j)

---

## 4. The CAP Theorem

The CAP Theorem states that it is impossible for a distributed data store to simultaneously provide more than two out of the following three guarantees:

1.  **Consistency (C)**: Every read receives the most recent write or an error. All nodes in the system see the same data at the same time.
2.  **Availability (A)**: Every request receives a (non-error) response, without the guarantee that it contains the most recent write.
3.  **Partition Tolerance (P)**: The system continues to operate despite an arbitrary number of messages being dropped (or delayed) by the network between nodes.

In modern distributed systems, network partitions are a reality, so **Partition Tolerance (P) is mandatory**. The real trade-off is between Consistency and Availability.

* **CP (Consistent & Partition Tolerant)**: The system sacrifices availability to prevent returning inconsistent data during a partition. (e.g., MongoDB, BigTable)
* **AP (Available & Partition Tolerant)**: The system remains available during a partition but may return stale or outdated data. (e.g., Cassandra, CouchDB)

---

## 5. Caching

Caching is the process of storing copies of files or data in a temporary storage location (a cache) so that they can be accessed more quickly.

### Caching Strategies
* **Application Server Cache**: The cache is placed directly on a request layer node (in-memory or on disk). This is fast but can lead to data duplication if multiple nodes cache the same data.
* **Distributed Cache**: The cache is partitioned and spread out across multiple servers. This is highly scalable. A consistent hashing function is often used to determine which node holds a particular piece of data.
* **Global Cache**: All request nodes share a single cache server.
* **Content Delivery Network (CDN)**: A specialized cache for static media (images, videos, CSS) distributed geographically to serve content to users from a nearby location.

### Cache Invalidation
Ensuring that cached data remains consistent with the primary data source (the database).

* **Write-Through Cache**: Data is written to both the cache and the database at the same time. This ensures complete data consistency but adds latency to write operations.
* **Write-Around Cache**: Data is written directly to the database, bypassing the cache. Data is loaded into the cache only on a read miss, which can result in higher read latency for recently written data.
* **Write-Back Cache**: Data is written only to the cache first. The write to the database happens after a delay. This offers low latency and high throughput but increases the risk of data loss if the cache fails before the data is persisted.

### Cache Eviction Policies
Algorithms used to decide which items to discard when the cache is full:
* **LRU (Least Recently Used)**: Discards the item that hasn't been used for the longest time.
* **LFU (Least Frequently Used)**: Discards the item that has been accessed the fewest times.
* **FIFO (First-In, First-Out)**: Discards the oldest item.
* **MRU (Most Recently Used)**: Discards the most recently used item.

---

## 6. Data Partitioning (Sharding)

Sharding is the process of splitting up a large database into smaller, faster, more manageable parts called shards. This is a form of horizontal scaling.

### Partitioning Methods
* **Horizontal Partitioning**: Splits a table by its rows, placing different rows into different shards. For example, users with IDs 1-1000 go to Shard A, and users 1001-2000 go to Shard B.
* **Vertical Partitioning**: Splits a table by its columns, placing different features into different shards. For example, user profile information goes to one shard, while their photos go to another.
* **Directory-Based Partitioning**: A lookup service (or directory) maintains a map of where each piece of data is located. This provides flexibility but adds another component that could fail.

### Common Problems with Sharding
* **Joins**: Performing joins across different shards is inefficient and complex. A common solution is to **denormalize** the database so that queries can be satisfied from a single table.
* **Referential Integrity**: Enforcing foreign key constraints across shards is not typically supported by databases. This logic must be handled at the application level.
* **Rebalancing**: If data or load becomes unevenly distributed, or if you add more servers, you may need to rebalance the shards. This can be a complex and intensive operation that may cause downtime.

---

## 7. Other Key Components

### Indexes
An index is a data structure used to improve the speed of data retrieval from a database. While it speeds up read operations (`SELECT`), it slows down write operations (`INSERT`, `UPDATE`) because the index must also be updated.

### Proxies
A proxy server acts as an intermediary for requests from clients seeking resources from other servers. Proxies can be used to:
* Filter and log requests.
* Cache frequently accessed resources.
* Perform **collapsed forwarding**: merging multiple requests for the same resource into a single request to the backend.
* Encrypt/decrypt traffic and modify headers.

### Queues
Queues enable asynchronous communication, allowing services to be decoupled. A service can send a message to a queue and immediately continue its work without waiting for a response.
* **Benefits**: Helps manage high loads, provides fault tolerance (failed requests can be retried), and improves system resilience.
* **Implementations**: RabbitMQ, ActiveMQ, ZeroMQ.

---

## 8. Consistent Hashing

Consistent hashing is a special kind of hashing that minimizes the number of keys that need to be remapped when a distributed hash table is resized (i.e., when servers are added or removed).

### How it Works
1.  Imagine a ring of all possible hash values.
2.  Each server is mapped to a point on the ring by hashing its name or IP address.
3.  To store a key, it is hashed to a point on the ring. The key is then stored on the **first server encountered moving clockwise** from the key's position.
4.  When a server is added, only the keys that fall in the arc before it need to be moved.
5.  To handle unbalanced loads, each physical server is mapped to multiple **virtual nodes** on the ring, which distributes keys more evenly.

---

## 9. Client-Server Communication Protocols

### AJAX Polling
The client repeatedly sends HTTP requests to the server at fixed intervals to check for new data. This is inefficient as many responses may be empty.

### HTTP Long-Polling
The client makes an HTTP request, and the server keeps the connection open until it has new data to send or a timeout occurs. This is more efficient than regular polling as it eliminates empty responses.

### WebSockets
Provides a **persistent, full-duplex (bi-directional)** communication channel over a single TCP connection. Both the client and server can send data at any time, making it ideal for real-time applications like chat or online gaming.

### Server-Sent Events (SSE)
The client establishes a persistent connection with the server, which can then **push data to the client (uni-directional)** whenever new information is available. This is simpler than WebSockets and is best for cases where you only need one-way, real-time data flow from the server to the client (e.g., stock tickers, notifications).
