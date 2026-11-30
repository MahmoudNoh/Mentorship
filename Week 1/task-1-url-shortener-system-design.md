# URL Shortener - High-Level Design (HLD)

## Overview

A simple system that allows users to create short URLs
from long URLs. When someone opens a short URL,
the system redirects them to the original URL.

## Part 1: Requirements

### 1.1 Functional Requirements

| ID | Requirement | Version |
| --- | --- | --- |
| FR-01 | Create a unique short URL | V1 |
| FR-02 | Redirect users to the original URL | V1 |
| FR-03 | Prevent duplicate short codes | V1 |
| FR-04 | Allow users to create custom aliases | V1 |
| FR-05 | Allow users to set an expiry date for links | V1 |
| FR-06 | Show basic analytics, such as click count | V1 |
| FR-07 | Show advanced analytics, such as country and browser | V2 |
| FR-08 | Allow free accounts to create up to 5 links | V1 |
| FR-09 | Allow paid accounts to create more than 5 links | V2 |

### 1.2 Non-functional Requirements

| ID | Requirement | Target |
| --- | --- | --- |
| NFR-01 | Scalability | Support 100M new URLs per month |
| NFR-02 | Latency | Redirect requests within 100ms at p99 |
| NFR-03 | Availability | 99.9% uptime |
| NFR-04 | Security | Limit URL creation to 10 requests per minute per user |

### 1.3 Out of Scope (V1)

| Feature | Reason |
| --- | --- |
| Advanced analytics charts | Focus on basic features first and add charts later |
| Paid accounts | Start with free accounts and add payments and subscriptions later |

Note: Advanced analytics data will be collected in V1,
but charts will be available in V2.



-----------------------

## Part 2: Capacity Estimation

### Assumptions

- 100 million new URLs per month.
- Read-to-write ratio: 100:1.
- 30 days per month.
- 500 bytes per database record.
- Store all URL records for 5 years.

### 2.1 Write and Read Requests per Second

Seconds per month:  30 × 24 × 60 × 60 = 2,592,000 seconds

Write requests per second: 100,000,000 / 2,592,000 = 38.58 RPS

Read requests per second:  38.58 × 100 = 3,858 RPS
Write : Read =>  38.58 : 3,858


### 2.2 Storage Needed Over 5 Years

Total records:

100,000,000 × 12 × 5 x 500 = 3,000 GB = 3 TB


### 2.3 Bandwidth In/Out

#### Assumptions

| Operation | Request Size | Response Size |
| --- | --- | --- |
| Create URL | 500 bytes | 200 bytes |
| Redirect | 200 bytes | 500 bytes |

#### Bandwidth In

- Write: 38.58 × 500 = 19,290 bytes/s
- Read: 3,858 × 200 = 771,600 bytes/s
- Total: 19,290 + 771,600 = 790,890 bytes/s
- Total Bandwidth In ≈ 0.79 MB/s (6.33 Mbps)

#### Bandwidth Out

- Write: 38.58 × 200 = 7,716 bytes/s
- Read: 3,858 × 500 = 1,929,000 bytes/s
- Total: 7,716 + 1,929,000 = 1,936,716 bytes/s
- Total Bandwidth Out ≈ 1.94 MB/s (15.49 Mbps)



-----


## Part 3: High-Level Design

### 3.1 HLD Diagram

![HLD Diagram](diagrams/hld_diagram.png)

### 3.2 Create Short URL Flow

![Create Short URL Flow](diagrams/create_short_url_flow.png)

1. The client sends a request containing the long URL.
2. The load balancer forwards the request to an available application server.
3. The application server validates the request data.
4. The application server generates a unique short code.
5. The application server stores the URL data in the database.
6. The database confirms that the URL was created.
7. The application server returns a `201 Created` response with the short URL through the load balancer.

### 3.3 Redirect Flow

![Redirect Flow](diagrams/redirect_flow.png)

1. The client opens a short URL.
2. The load balancer forwards the request to an application server.
3. The application server checks the cache using the short code.
4. Cache Hit: Get the URL data from the cache.
5. Cache Miss: Get the URL data from the database and update the cache if the link is valid.
6. If the URL does not exist or has expired, return `404 Not Found`.
7. Return a `302 Found` response with the original URL in the Location header.
8. The browser redirects the user to the original URL.

### 3.4 Component Responsibilities

| Component | Responsibility |
| --- | --- |
| Client | Sends requests and follows redirects. |
| Load Balancer | Distributes requests between application servers. |
| Application Server | Validates requests, creates short URLs, and handles redirects. |
| Database (MySQL) | Stores URLs, short codes, expiry dates, and link data. |
| Cache (Redis) | Stores frequently accessed URLs to reduce database requests and improve response time. |



--------

## Part 4: Key Decisions

### 4.1 Short Code Generation

I will use hashing with a counter to generate short codes.
I will check if the code already exists before saving it.
I will also use a unique database constraint.

If the code already exists, I will increase the counter and try again.

**Trade-offs:**
- Short codes are harder to predict.
- Extra database checks and retries may be needed.

### 4.2 SQL or NoSQL

I will use MySQL because:

- I have experience with SQL databases.
- The data has a clear structure.
- Indexes help find short codes quickly.
- Unique constraints prevent duplicate short codes.

**Trade-off:** Scaling SQL across multiple servers can be more difficult.

### 4.3 Caching and Eviction Policy

I will use Redis to store frequently accessed URLs.

The application server will check Redis before accessing the database.

I will use LRU (Least Recently Used) to remove the least
recently accessed items when the cache is full.

### 4.4 Single Point of Failure (SPOF)

The database is a single point of failure.
If it goes down, the system cannot create new URLs
or retrieve URLs that are not cached.

I will use database replication with a primary and
a standby database.

If the primary database fails, the standby database
can take over using automatic failover.

