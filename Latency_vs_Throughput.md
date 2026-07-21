# ⚡ Latency vs Throughput

Latency and throughput are two fundamental performance metrics in system
design.

## ⏱️ Latency

**Latency** is the time taken for a single request to travel through the
system and receive a response.

### Units

-   Milliseconds (ms)
-   Microseconds (µs)
-   Seconds (s)

Example:

``` text
Client --> Server --> Client

Total Time = 120 ms
Latency = 120 ms
```

------------------------------------------------------------------------

## 🚀 Throughput

**Throughput** is the number of requests a system can process in a given
amount of time.

### Units

-   Requests Per Second (RPS)
-   Transactions Per Second (TPS)
-   Queries Per Second (QPS)

Example:

``` text
Throughput = 5,000 Requests/Second
```

------------------------------------------------------------------------

## 🏎️ Real-Life Analogy

**Latency:** Time one customer spends at a checkout counter.

**Throughput:** Total number of customers served in one hour.

------------------------------------------------------------------------

## 📊 Comparison

  Latency                  Throughput
  ------------------------ ------------------------------
  Measures response time   Measures processing capacity
  Lower is better          Higher is better
  ms, µs, s                RPS, TPS, QPS
  Focuses on one request   Focuses on many requests

------------------------------------------------------------------------

## 🎯 Example

``` http
GET /users
```

### Scenario 1

-   Latency: 50 ms
-   Throughput: 100 RPS

### Scenario 2

-   Latency: 150 ms
-   Throughput: 10,000 RPS

------------------------------------------------------------------------

## 📈 Relationship

-   Lower latency often improves throughput.
-   Very high throughput can increase latency when resources are
    saturated.
-   Good systems optimize both.

------------------------------------------------------------------------

## 💡 Improve Latency

-   Better algorithms
-   Redis caching
-   Faster database queries
-   Reduce network hops

## 🚀 Improve Throughput

-   Horizontal scaling
-   Load balancer
-   Async processing
-   Message queues
-   Batch processing

------------------------------------------------------------------------

## 💼 Interview Tip

Example:

-   Payment API latency = 100 ms
-   Payment API throughput = 20,000 TPS

A successful system provides both fast responses and high processing
capacity.

------------------------------------------------------------------------

## 📝 Key Takeaways

-   **Latency = Time per request**
-   **Throughput = Requests processed over time**
-   Lower latency improves user experience.
-   Higher throughput improves system capacity.
