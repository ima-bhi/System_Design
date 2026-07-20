# 🚀 Performance vs Scalability

Performance and scalability are two of the most important concepts in
system design. While they are related, they measure different aspects of
a system.

------------------------------------------------------------------------

# 📖 Definitions

## ⚡ Performance

**Performance** refers to **how fast a system responds** to a request
under a given workload.

It answers questions like:

-   How quickly does the API respond?
-   How long does a database query take?
-   How much CPU or memory is being used?
-   How many requests can be processed per second?

### Common Metrics

  -----------------------------------------------------------------------
  Metric                        Description
  ----------------------------- -----------------------------------------
  **Latency**                   Time taken to complete a request (e.g.,
                                100 ms)

  **Response Time**             Time between sending a request and
                                receiving a response

  **Throughput**                Number of requests processed per second

  **CPU Usage**                 Processor utilization

  **Memory Usage**              RAM consumed by the application
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 📈 Scalability

**Scalability** refers to a system's ability to **handle increasing
workload** without a significant drop in performance.

It answers questions like:

-   Can the system handle 10× more users?
-   Can it process millions of requests?
-   Can we add more servers instead of replacing existing ones?
-   Will response time remain acceptable as traffic grows?

------------------------------------------------------------------------

# 🏎️ Real-Life Analogy

Imagine a restaurant.

### Performance

Performance is **how quickly a chef prepares one order**.

-   Fast chef → High performance
-   Slow chef → Poor performance

### Scalability

Scalability is **how well the restaurant handles more customers**.

When 500 customers arrive:

-   Hire more chefs
-   Add more tables
-   Open another kitchen

The restaurant continues serving customers efficiently.

------------------------------------------------------------------------

# 📊 Performance vs Scalability

  -----------------------------------------------------------------------
  Performance                         Scalability
  ----------------------------------- -----------------------------------
  Focuses on **speed**                Focuses on **growth**

  Improves response time              Improves capacity

  Measured in latency                 Measured in supported workload

  Can be improved by optimizing code  Can be improved by adding resources

  Example: Faster database query      Example: More application servers
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 🎯 Example

``` http
GET /users
```

**Initial System**

-   100 users
-   1 server
-   Response time: **80 ms**

**Traffic Increases**

-   100,000 users
-   1 server

Result:

-   CPU reaches 100%
-   Response time increases to 5 seconds
-   Requests begin to fail

The system has **poor scalability**.

**Scaling the System**

-   Add 5 application servers
-   Add a Load Balancer
-   Add Redis Cache

Result:

-   Response time: **120 ms**
-   Handles 100,000 users successfully

The system has **good scalability**.

------------------------------------------------------------------------

# 📈 Visual Representation

## Performance

``` text
Response Time (ms)

500 ┤
400 ┤
300 ┤
200 ┤
100 ┤■■ Good Performance
 50 ┤■■ Excellent Performance
    └────────────────────────► Time
```

## Scalability

``` text
Users

1M ┤                 ●
   ┤             ●
500K┤         ●
   ┤      ●
100K┤   ●
   └────────────────────────► Servers
      1   2   4   8   16
```

------------------------------------------------------------------------

# 🔄 Vertical vs Horizontal Scaling

## ⬆️ Vertical Scaling (Scale Up)

Increase the resources of a single server.

**Examples**

-   More CPU
-   More RAM
-   Faster SSD

**Pros**

-   Easy to implement
-   No application changes required

**Cons**

-   Hardware limits
-   Expensive
-   Single point of failure

------------------------------------------------------------------------

## ↔️ Horizontal Scaling (Scale Out)

Add more servers to distribute the workload.

``` text
Users
  │
Load Balancer
 ├── Server 1
 ├── Server 2
 └── Server 3
```

**Pros**

-   Handles massive traffic
-   High availability
-   Fault tolerant

**Cons**

-   More complex architecture
-   Requires distributed coordination

------------------------------------------------------------------------

# 💡 Interview Tip

### High Performance but Poor Scalability

-   20 ms response time
-   Crashes when traffic spikes

### High Scalability but Moderate Performance

-   150 ms response time
-   Supports millions of users

> **Goal:** Build systems with both excellent performance and strong
> scalability.

------------------------------------------------------------------------

# 📝 Key Takeaways

-   **Performance** = How fast the system is.
-   **Scalability** = How well the system handles growth.
-   Improve performance using **better algorithms, caching, and
    optimized queries**.
-   Improve scalability using **load balancing, horizontal scaling,
    replication, sharding, caching, and asynchronous processing**.
-   Great systems balance **performance, scalability, reliability,
    availability, and cost**.
