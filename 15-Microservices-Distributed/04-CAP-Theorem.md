# CAP Theorem

## What Is the CAP Theorem?

The CAP theorem states that a distributed system can only guarantee **two out of three** properties at the same time:

```
   Consistency (C)
       /\
      /  \
     /    \
    /  Pick \
   /   Two   \
  /____________\
Availability (A) — Partition Tolerance (P)
```

| Property               | Meaning                                              |
|-----------------------|------------------------------------------------------|
| **C**onsistency        | Every read returns the most recent write             |
| **A**vailability       | Every request gets a response (even if stale)        |
| **P**artition Tolerance| System works even when network between nodes fails   |

---

## The Three Properties Explained

### Consistency

Every node returns the **same, latest data** at the same time:

```
User writes "price = $100" to Node 1

Consistent:
  Node 1: price = $100  ✓
  Node 2: price = $100  ✓  (synced before responding)
  Node 3: price = $100  ✓

Inconsistent:
  Node 1: price = $100  ✓
  Node 2: price = $90   ✗  (stale data)
  Node 3: price = $100  ✓
```

### Availability

Every request gets a **non-error response**, even if the data might be outdated:

```
Available:
  Request → Node 2 → Response (even if data is stale): "price = $90"

Not Available:
  Request → Node 2 → Error/Timeout: "Service unavailable"
```

### Partition Tolerance

The system **continues to work** when network communication between nodes fails:

```
Normal:
  Node 1 ←→ Node 2 ←→ Node 3  (all connected)

Network Partition:
  [Node 1, Node 2] ←✗→ [Node 3]  (Node 3 is isolated)

Partition Tolerant:
  System still accepts requests on both sides of the partition

Not Partition Tolerant:
  System shuts down until the network heals
```

---

## Why Can't We Have All Three?

When a network partition happens (P is forced on you), you must choose:

```
Network partition between Node A and Node B:

Option 1: Choose Consistency (CP)
  → Block requests until nodes sync up
  → Some requests get errors (lose Availability)
  → But every response is correct

Option 2: Choose Availability (AP)
  → Both nodes keep accepting requests
  → Every request gets a response
  → But responses might be stale/conflicting (lose Consistency)
```

> In real distributed systems, **network partitions will happen** — so P is non-negotiable. The real choice is between C and A.

---

## CP vs AP Systems

### CP — Consistency + Partition Tolerance

Sacrifices availability during partitions:

```
Example: Bank transfer
  If Node A and Node B can't communicate:
  → Reject transactions until they can sync
  → "Sorry, service temporarily unavailable"
  → But your balance is ALWAYS correct

CP systems:
  ✓ Strong consistency — reads always return latest data
  ✗ Some requests fail during network issues
```

| Technology        | Type | Notes                                    |
|------------------|------|------------------------------------------|
| SQL Server        | CP   | ACID transactions, strong consistency    |
| PostgreSQL        | CP   | Strong consistency by default            |
| MongoDB (default) | CP   | Write concern majority                  |
| Redis (cluster)   | CP   | Can reject writes during failover       |
| Consul            | CP   | Strong consistency for service discovery |

### AP — Availability + Partition Tolerance

Sacrifices consistency during partitions:

```
Example: Social media feed
  If Node A and Node B can't communicate:
  → Both keep serving requests
  → User might see slightly outdated posts
  → But the service never goes down

AP systems:
  ✓ Always responds — great uptime
  ✗ Might return stale data temporarily
  ✗ Conflicts resolved later ("eventual consistency")
```

| Technology        | Type | Notes                                    |
|------------------|------|------------------------------------------|
| Cassandra         | AP   | Tunable consistency levels               |
| DynamoDB          | AP   | Eventually consistent reads by default   |
| CouchDB           | AP   | Multi-master replication                 |
| DNS               | AP   | Cached, eventually updated               |

---

## Eventual Consistency

The most common approach in microservices — data will **eventually** be consistent across all nodes, but there's a brief window where it's not:

```
T=0s: Write "price = $100" to Node 1
T=0s: Node 2 still shows "price = $90"  (stale)
T=0s: Node 3 still shows "price = $90"  (stale)

T=2s: Replication completes
T=2s: Node 2 shows "price = $100"  ✓ (consistent)
T=2s: Node 3 shows "price = $100"  ✓ (consistent)

Eventual consistency: all nodes agree... eventually.
Window of inconsistency: 0-2 seconds
```

---

## CAP in Microservices

```
Each microservice makes its own CAP trade-off:

UserService (CP):
  → Strong consistency for auth/profiles
  → Better to reject login than return wrong user

ProductService (AP):
  → Products rarely change
  → OK to show slightly stale price for a second
  → Service must always be available for browsing

OrderService (CP):
  → Order total must be correct
  → Better to fail than charge the wrong amount

SearchService (AP):
  → Search results can be slightly outdated
  → Must always return results quickly
```

---

## Strategies for Handling Inconsistency

| Strategy              | How It Works                                    |
|----------------------|------------------------------------------------|
| Saga pattern          | Compensating transactions across services      |
| Eventual consistency  | Accept brief staleness, sync in background     |
| Event sourcing        | Store events, rebuild current state             |
| CQRS                  | Separate read/write models with async sync     |
| Conflict resolution   | Last-write-wins, merge, manual resolution      |

---

## Summary

| Concept                    | Description                                       |
|---------------------------|---------------------------------------------------|
| CAP theorem                | Choose 2 of 3: Consistency, Availability, Partition Tolerance |
| Consistency                | Every read returns the latest write              |
| Availability               | Every request gets a response                    |
| Partition tolerance         | System works despite network failures           |
| CP system                  | Consistent but may reject requests (SQL, MongoDB)|
| AP system                  | Available but may return stale data (Cassandra)  |
| Eventual consistency        | Data syncs across nodes over time               |
| In practice                | P is mandatory — choose between C and A          |
| Per-service decision       | Each microservice can choose differently         |
