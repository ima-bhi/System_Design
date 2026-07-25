# 🌐 CAP Theorem

CAP Theorem is one of the fundamental concepts in distributed systems.
It states that **during a network partition, a distributed system cannot
simultaneously guarantee both Consistency and Availability.**

CAP stands for:

-   **C --- Consistency**
-   **A --- Availability**
-   **P --- Partition Tolerance**

> **Key Idea:** In a distributed system, **Partition Tolerance is
> usually mandatory**, so when a partition occurs, you must choose
> between **Consistency (CP)** or **Availability (AP)**.

------------------------------------------------------------------------

# 📖 The Three Properties

## ✅ Consistency (C)

Every client reads the **latest committed data**, regardless of which
server it connects to.

Example:

``` text
User updates account balance to $500

Server A = $500
Server B = $500
Server C = $500
```

All users immediately see **\$500**.

**Pros** - Correct data - No stale reads

**Cons** - Requests may wait during failures.

------------------------------------------------------------------------

## ⚡ Availability (A)

Every request receives a response, even if some servers are unavailable.

The response may contain **stale data**.

Example:

``` text
Server A ❌

Client → Server B ✅

Response Returned
```

------------------------------------------------------------------------

## 🌍 Partition Tolerance (P)

The system continues operating even when servers cannot communicate.

``` text
Data Center A  X------Network Failure------X  Data Center B
```

Modern distributed systems are expected to tolerate partitions.

------------------------------------------------------------------------

# 📊 CAP Triangle

``` text
          Consistency
               ▲
              / \
             /   \
            /     \
 Availability ----- Partition Tolerance
```

------------------------------------------------------------------------

# 🔄 CP vs AP

## CP (Consistency + Partition Tolerance)

-   Latest data is always returned.
-   Some requests may fail or wait.

Examples: - ZooKeeper - etcd - HBase

------------------------------------------------------------------------

## AP (Availability + Partition Tolerance)

-   Every request gets a response.
-   Data may be temporarily inconsistent.
-   Replicas synchronize later (eventual consistency).

Examples: - Cassandra - Riak - Dynamo-style databases

------------------------------------------------------------------------

# ❓ Why Not CA?

A pure **CA** system is only realistic when there is **no network
partition**, such as a single-node database.

In distributed systems, network failures are inevitable, so practical
systems choose **CP** or **AP**.

------------------------------------------------------------------------

# 🏦 Real-Life Analogy

Imagine two bank branches connected over a network.

**CP:** Stop withdrawals until balances synchronize.

**AP:** Continue withdrawals even if balances temporarily differ.

------------------------------------------------------------------------

# 🔥 Practical Examples

## 1. Banking Transaction (CP)

Customer transfers **\$1,000** while data centers lose connectivity.

Without CP:

``` text
DC A Balance = $9,000
DC B Balance = $10,000
```

Incorrect balances.

With CP:

``` text
Transfer Pending...
Please try again later.
```

Consistency is preserved.

------------------------------------------------------------------------

## 2. WhatsApp Messaging (AP)

You send:

``` text
Hi
```

Network is unavailable.

WhatsApp shows:

``` text
✓ Sending...
```

The message syncs later.

Availability is prioritized.

------------------------------------------------------------------------

## 3. Amazon Shopping Cart (AP)

Replica A:

``` text
Cart = iPhone 17
```

Replica B:

``` text
Cart = Empty
```

A few seconds later:

``` text
Cart = iPhone 17
```

Eventual consistency.

------------------------------------------------------------------------

## 4. Flight Booking (CP)

Only one seat remains.

Without CP:

``` text
Customer A ✔
Customer B ✔
```

Seat sold twice.

With CP:

``` text
Customer A ✔
Customer B ❌ Seat Unavailable
```

------------------------------------------------------------------------

## 5. Inventory System (CP)

Stock:

``` text
1 Laptop Remaining
```

Without consistency:

``` text
Order A ✔
Order B ✔
```

Overselling occurs.

------------------------------------------------------------------------

## 6. DNS (AP)

A cached DNS record returns the old IP while replication is in progress.

Users can still reach the website, and the cache refreshes later.

------------------------------------------------------------------------

## 7. Social Media Likes (AP)

You see:

``` text
101 Likes
```

Your friend sees:

``` text
100 Likes
```

Seconds later both see:

``` text
101 Likes
```

------------------------------------------------------------------------

# 📋 CP vs AP Use Cases

  System            Choice   Reason
  ----------------- -------- ------------------------------------
  Banking           CP       Correct balances
  Payment Gateway   CP       Prevent duplicate transactions
  Flight Booking    CP       Prevent double booking
  Inventory         CP       Prevent overselling
  WhatsApp          AP       Service should stay available
  Instagram Feed    AP       Stale feed is acceptable
  Amazon Cart       AP       Eventual consistency is acceptable
  DNS               AP       Cached records improve uptime

------------------------------------------------------------------------

# 💼 Interview Scenario

**Question**

> A payment service loses connectivity between two regions. Would you
> choose CP or AP?

**Expected Answer**

Choose **CP**. It's better to reject or delay transactions than risk
duplicate charges or inconsistent balances.

------------------------------------------------------------------------

# 💡 Common Interview Misconception

❌ "CAP means you can choose any two."

✅ Correct:

> **When a network partition occurs, you must choose between Consistency
> and Availability because Partition Tolerance is required in
> distributed systems.**

------------------------------------------------------------------------

# 📝 Key Takeaways

-   **Consistency** = Everyone reads the latest data.
-   **Availability** = Every request gets a response.
-   **Partition Tolerance** = System survives network failures.
-   Banking, payments, inventory, and bookings typically choose **CP**.
-   Messaging, social media, shopping carts, and DNS typically choose
    **AP**.
-   Always justify **CP vs AP** using **business requirements**, not
    theory alone.
