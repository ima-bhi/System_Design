# ⚡ Latency vs Throughput

Latency and throughput are two fundamental performance metrics in system
design. While they are closely related, they measure **different
aspects** of a system. Understanding both with **practical
calculations** is essential for backend engineers.

------------------------------------------------------------------------

# 📖 Definitions

## ⏱️ Latency

**Latency** is the time taken for **one request** to travel through the
system and receive a response.

**Formula**

``` text
Latency = Response Received Time - Request Sent Time
```

### Units

-   Milliseconds (ms)
-   Microseconds (µs)
-   Seconds (s)

### Example

``` text
Request Sent      : 10:00:00.000
Response Received : 10:00:00.120

Latency = 120 ms
```

------------------------------------------------------------------------

## 🚀 Throughput

**Throughput** is the number of requests a system can process in a given
amount of time.

**Formula**

``` text
Throughput = Total Successful Requests / Total Time
```

### Units

-   Requests Per Second (RPS)
-   Transactions Per Second (TPS)
-   Queries Per Second (QPS)

### Example

``` text
50,000 requests completed in 10 seconds

Throughput = 50,000 / 10 = 5,000 RPS
```

------------------------------------------------------------------------

# 🏎️ Real-Life Analogy

**Latency:** Time one customer spends at a checkout counter.

**Throughput:** Total customers served in one hour.

------------------------------------------------------------------------

# 📊 Comparison

  Latency                   Throughput
  ------------------------- ------------------------------
  Measures response time    Measures processing capacity
  Lower is better           Higher is better
  Unit: ms, µs, s           Unit: RPS, TPS, QPS
  Focuses on one request    Focuses on many requests
  Impacts user experience   Impacts system capacity

------------------------------------------------------------------------

# 🎯 Basic API Example

``` http
GET /users
```

### Scenario 1

-   Latency: **50 ms**
-   Throughput: **100 RPS**

Fast responses but low capacity.

### Scenario 2

-   Latency: **150 ms**
-   Throughput: **10,000 RPS**

Slightly slower responses but supports massive traffic.

------------------------------------------------------------------------

# 🔥 Practical Example 1 --- Login API

12,000 login requests arrive in one minute.

``` text
Throughput = 12,000 / 60 = 200 RPS
```

Average latency:

``` text
85 ms
```

Meaning:

-   Users wait \~85 ms
-   Server handles 200 requests every second

------------------------------------------------------------------------

# 🔥 Practical Example 2 --- Checkout API

Request breakdown:

``` text
Authentication = 15 ms
Inventory      = 25 ms
Payment        = 140 ms
Database       = 20 ms
```

Total latency:

``` text
15 + 25 + 140 + 20 = 200 ms
```

If the service completes **600 checkouts/sec**:

``` text
Latency   = 200 ms
Throughput = 600 TPS
```

------------------------------------------------------------------------

# 🔥 Practical Example 3 --- Thread Pool

Server:

-   100 worker threads
-   Each request = 50 ms

One thread:

``` text
1000 / 50 = 20 req/sec
```

Entire server:

``` text
100 × 20 = 2,000 RPS
```

If latency becomes **100 ms**:

``` text
1000 / 100 = 10 req/sec

100 × 10 = 1,000 RPS
```

👉 Doubling latency halves throughput.

------------------------------------------------------------------------

# 🔥 Practical Example 4 --- Load Balancer

One server:

-   Latency = 80 ms
-   Throughput = 400 RPS

Five servers:

``` text
400 × 5 = 2,000 RPS
```

Latency stays around **80--90 ms**, while capacity increases.

------------------------------------------------------------------------

# 🔥 Practical Example 5 --- Redis Cache

Without Redis:

``` text
API Logic = 20 ms
Database  = 450 ms

Total = 470 ms
```

With Redis:

``` text
API Logic = 20 ms
Redis     = 8 ms

Total = 28 ms
```

Improvement:

``` text
470 - 28 = 442 ms faster
```

------------------------------------------------------------------------

# 📈 Relationship

-   Lower latency often improves throughput.
-   High throughput can increase latency when CPU, memory, or databases
    become bottlenecks.
-   Good systems optimize both.

------------------------------------------------------------------------

# 📊 Production Metrics

``` text
Requests/sec : 1,200
Average      : 95 ms
P95          : 180 ms
P99          : 420 ms
CPU          : 72%
Memory       : 65%
Error Rate   : 0.4%
```

  Metric       Meaning
  ------------ -------------------------------------------
  Average      Mean response time
  P95          95% of requests complete within this time
  P99          99% of requests complete within this time
  RPS          Requests processed per second
  Error Rate   Failed requests percentage

------------------------------------------------------------------------

# 💡 Improve Latency

-   Better algorithms
-   Redis caching
-   Faster DB queries
-   Better indexes
-   Reduce network hops
-   Compress payloads

------------------------------------------------------------------------

# 🚀 Improve Throughput

-   Horizontal scaling
-   Load balancer
-   Async processing
-   Message queues
-   Batch processing
-   Connection pooling

------------------------------------------------------------------------

# 💼 Interview Questions

### Can a system have low latency but low throughput?

✅ Yes. Example: 20 ms response time but only 100 RPS.

### Can a system have high throughput but moderate latency?

✅ Yes. Example: 150 ms response time but 20,000 RPS.

### Does lower latency always increase throughput?

❌ No. CPU, disk, locks, or network can still limit throughput.

### Which affects user experience most?

✅ Latency.

### Which matters during traffic spikes?

✅ Throughput.

------------------------------------------------------------------------

# 📝 Key Takeaways

-   **Latency = Time per request**
-   **Throughput = Requests processed over time**
-   Lower latency improves user experience.
-   Higher throughput improves system capacity.
-   Explain concepts using **calculations and numbers** in interviews,
    not just definitions.
