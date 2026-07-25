# 🌐 CAP Theorem

CAP Theorem states that a distributed system cannot guarantee all three
of the following properties simultaneously:

-   **Consistency (C)**
-   **Availability (A)**
-   **Partition Tolerance (P)**

When a network partition occurs, a system must choose between
**Consistency** and **Availability**.

------------------------------------------------------------------------

## ✅ Consistency (C)

Every client sees the same, latest data.

Example:

``` text
User updates balance to $500

Server 1 = $500
Server 2 = $500
Server 3 = $500
```

------------------------------------------------------------------------

## ⚡ Availability (A)

Every request receives a response, even if some servers are unavailable.

The returned data may be stale.

------------------------------------------------------------------------

## 🌍 Partition Tolerance (P)

The system continues working even when communication between servers
fails.

``` text
DC A  X----Network Failure----X  DC B
```

------------------------------------------------------------------------

## 📊 CAP Triangle

``` text
          Consistency
               ▲
              / \
             /   \
            /     \
 Availability ----- Partition Tolerance
```

------------------------------------------------------------------------

## CP vs AP

### CP (Consistency + Partition Tolerance)

-   Always returns consistent data
-   May reject requests during partitions

Examples: - ZooKeeper - etcd - HBase

### AP (Availability + Partition Tolerance)

-   Always responds
-   May return stale data
-   Synchronizes later

Examples: - Cassandra - Riak - Dynamo-style databases

------------------------------------------------------------------------

## Why Not CA?

CA is possible only when there is no network partition (such as a
single-node system). In distributed systems, partitions are inevitable,
so practical systems choose either CP or AP.

------------------------------------------------------------------------

## 🏦 Bank Analogy

**CP**

-   Stop transactions until data is synchronized.
-   Correct balances, lower availability.

**AP**

-   Continue transactions during failures.
-   High availability, eventual consistency.

------------------------------------------------------------------------

## 📋 Comparison

  Property              Meaning
  --------------------- ------------------------------------
  Consistency           Same latest data everywhere
  Availability          Every request gets a response
  Partition Tolerance   Continues despite network failures

------------------------------------------------------------------------

## 💼 Interview Tip

The common statement "Choose any two of three" is misleading.

The correct interpretation is:

> During a **network partition**, you must choose between
> **Consistency** and **Availability** because **Partition Tolerance is
> essential** in distributed systems.

------------------------------------------------------------------------

## 📝 Key Takeaways

-   C = Latest data everywhere.
-   A = Every request gets a response.
-   P = System survives network failures.
-   Most distributed systems are either **CP** or **AP**.
-   CAP matters only when a partition occurs.
