# Eventual Consistency

## 1. Eventual Consistency

Eventual consistency is a consistency model that guarantees that if no new updates are made to a data item, all replicas will eventually converge to the same value, assuming communication and synchronization eventually succeed.

Unlike linearizability, eventual consistency does not guarantee that every read observes the latest completed write.

Replicas may temporarily maintain different versions of the same data due to asynchronous replication, network delays or node failures.

### Example

Consider three replicas initially storing X = 100.

A client updates X to 200 through Replica R1.

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

During this period, different clients may observe different values.

```text
Client A -> R1 -> X = 200
Client B -> R2 -> X = 100
Client C -> R3 -> X = 100
```

The update is eventually propagated to the remaining replicas.

```text
R1: X = 200
      |
      +-----> R2: X = 200
      |
      +-----> R3: X = 200
```

All replicas eventually converge to the same value.

### Fundamental Properties

- Replicas may temporarily contain different versions.
- Reads may return stale data.
- Updates can be propagated asynchronously.
- No fixed convergence time is guaranteed.
- Concurrent updates require appropriate conflict resolution.
- Replicas eventually converge if updates stop and synchronization succeeds.

The term "eventual" does not specify whether convergence takes milliseconds, seconds or minutes.

### Limitations

Eventual consistency alone does not guarantee:

- Linearizability.
- Causal ordering.
- Read-your-writes consistency.
- Monotonic reads.
- Preservation of every concurrent update.

These guarantees require additional mechanisms.

---

## 2. Strong Eventual Consistency (SEC)

Strong Eventual Consistency strengthens eventual consistency by guaranteeing that replicas that have received and incorporated the same set of updates reach equivalent states, regardless of the order in which those updates were delivered, subject to the protocol's delivery requirements.

Traditional eventual consistency guarantees eventual convergence, whereas SEC additionally guarantees strong convergence.

### Fundamental Properties

SEC is commonly characterized by three properties:

1. **Eventual Delivery:** Updates eventually reach all correct replicas.
2. **Strong Convergence:** Replicas that have incorporated the same set of updates have equivalent states.
3. **Termination:** Operations complete in a finite number of steps under the model's assumptions.

### Example: Distributed Counter

Consider two replicas maintaining a counter initially equal to 0.

Two independent increment operations occur:

```text
Operation A: Increment by 5
Operation B: Increment by 3
```

The replicas receive these operations in different orders.

```text
Replica R1:

Initial value = 0
Apply A       = 5
Apply B       = 8

Replica R2:

Initial value = 0
Apply B       = 3
Apply A       = 8
```

Both replicas converge to the same value because addition is commutative.

```text
0 + 5 + 3 = 0 + 3 + 5 = 8
```

Once both replicas have incorporated the same updates, their states are equivalent.

This example assumes each increment is applied exactly once. Duplicate delivery must be handled through deduplication or an appropriate CRDT design.

### Role of CRDTs

Conflict-free Replicated Data Types (CRDTs) are data structures designed to support deterministic convergence despite concurrent updates.

They achieve convergence through carefully defined update and merge semantics.

Common examples include:

- G-Counter: Grow-only counter.
- PN-Counter: Counter supporting increments and decrements.
- G-Set: Grow-only set.
- OR-Set: Observed-remove set.
- LWW-Register: Last-write-wins register.

State-based CRDTs commonly use merge operations with the following properties:

| Property | Meaning |
|----------|---------|
| Commutativity | merge(A, B) = merge(B, A) |
| Associativity | merge(merge(A, B), C) = merge(A, merge(B, C)) |
| Idempotency | merge(A, A) = A |

These properties allow replicas to merge states despite different synchronization orders and duplicate state deliveries.

Operation-based CRDTs instead rely on appropriate operation semantics and delivery guarantees, such as causal delivery and deduplication where required.

### Important Distinction

Strong Eventual Consistency is not the same as strong consistency.

SEC does not guarantee that every replica immediately observes the latest update.

It guarantees that replicas incorporating the same updates reach equivalent states.

---

## 3. Eventual Consistency vs. Strong Eventual Consistency

| Property | Eventual Consistency | Strong Eventual Consistency |
|----------|----------------------|-----------------------------|
| Eventual replica convergence | Guaranteed under appropriate assumptions | Guaranteed under appropriate assumptions |
| Temporary replica divergence | Allowed | Allowed |
| Stale reads | Allowed | Allowed |
| Equivalent states after incorporating the same updates | Not necessarily guaranteed immediately | Guaranteed |
| Independence from permitted update delivery orders | Not necessarily guaranteed | Guaranteed |
| Additional reconciliation | May be required | Convergence follows from the protocol's semantics |
| Latest completed write visibility | Not guaranteed | Not guaranteed |

The fundamental difference is that eventual consistency specifies an eventual outcome, whereas SEC provides a stronger guarantee about how replica states relate after incorporating the same updates.

---

## 4. Replica Convergence

Replica convergence is the process through which replicas with different states eventually reach equivalent logical states.

Replica divergence can occur because of:

- Asynchronous replication.
- Network partitions.
- Node failures.
- Concurrent writes.
- Out-of-order message delivery.
- Missed replication updates.

### Convergence Without Conflicting Writes

Consider the following replica states:

```text
R1: X = 300, Version = V3
R2: X = 200, Version = V2
R3: X = 100, Version = V1
```

Assuming V3 causally supersedes V2 and V1, the system can propagate V3 to the remaining replicas.

```text
Before synchronization:

R1: V3
R2: V2
R3: V1

After synchronization:

R1: V3
R2: V3
R3: V3
```

The replicas converge by propagating the causally newer version.

### Convergence With Concurrent Writes

Consider two replicas independently updating the same object.

```text
Initial state:

X = 100
Version = [0, 0]
```

Concurrent updates:

```text
Replica A:
    X = 200
    Version = [1, 0]

Replica B:
    X = 300
    Version = [0, 1]
```

Neither version vector dominates the other.

The system must reconcile these concurrent versions before reaching a common state.

Possible reconciliation mechanisms include:

- Last-Write-Wins (LWW).
- Application-level conflict resolution.
- CRDT-based merging.
- Preserving conflicting versions for subsequent reconciliation.

### Mechanisms Supporting Replica Convergence

| Mechanism | Functionality |
|-----------|---------------|
| Read Repair | Repairs stale replicas when inconsistencies are discovered during reads. |
| Anti-Entropy | Periodically compares and synchronizes replica states. |
| Merkle Trees | Efficiently identify differing portions of replicated data. |
| Hinted Handoff | Temporarily retains updates intended for unavailable replicas. |
| Gossip Protocols | Disseminate information and, in some systems, updates among distributed nodes. |
| Version Vectors | Identify causally newer and concurrent versions. |
| CRDTs | Provide deterministic convergence through defined merge or operation semantics. |

### Convergence vs. Correctness

Replica convergence does not necessarily mean that every update has been preserved.

For example, two replicas using Last-Write-Wins may converge by discarding one of two concurrent updates.

```text
Replica A: X = 200
Replica B: X = 300

LWW selects X = 300.

Final state:

Replica A: X = 300
Replica B: X = 300
```

Both replicas have converged, but the update of X = 200 has been discarded.

Therefore, convergence and preservation of application-level correctness are separate concerns.

---

## 5. Tunable Consistency

Tunable consistency allows applications to configure consistency requirements according to the needs of individual operations.

Instead of enforcing a single consistency level for every operation, the system allows clients to select different read and write acknowledgement requirements.

This is commonly used in quorum-based distributed databases such as Apache Cassandra.

### Quorum Parameters

```text
N = Total number of replicas for a data item
W = Number of replica acknowledgements required for a write
R = Number of replica responses required for a read
```

The standard quorum intersection condition is:

```text
W + R > N
```

When this condition is satisfied, every read quorum intersects every write quorum, assuming fixed replica membership.

This allows a successful read to discover an acknowledged write, provided the replicas store the relevant data and the protocol correctly handles versions.

However, quorum intersection alone does not guarantee linearizability.

### Example

Consider a replication factor of N = 3.

Different configurations provide different trade-offs.

| W | R | W + R > N | Behaviour |
|---|---|-----------|-----------|
| 1 | 1 | No | Low acknowledgement requirements, possible stale reads |
| 2 | 2 | Yes | Balanced read and write quorum requirements |
| 3 | 1 | Yes | Higher write coordination, lower read coordination |
| 1 | 3 | Yes | Lower write coordination, higher read coordination |
| 3 | 3 | Yes | Highest acknowledgement requirements, reduced availability |

### Write-Optimized Configuration

```text
N = 3
W = 1
R = 3
```

A write requires acknowledgement from only one replica.

A read requires responses from all three replicas.

```text
Write -> Wait for one replica

Read  -> Wait for all three replicas
```

Advantages:

- Lower write acknowledgement latency.
- Writes can complete even when some replicas are unavailable.

Limitations:

- Reads require more coordination.
- Reads cannot complete if any required replica is unavailable.
- An acknowledged write may initially have only one durable copy.

### Read-Optimized Configuration

```text
N = 3
W = 3
R = 1
```

A write requires acknowledgement from all three replicas.

A read requires a response from only one replica.

Advantages:

- Lower read coordination overhead.
- Reads can complete when some replicas are unavailable.

Limitations:

- Writes require more coordination.
- Writes cannot complete if any replica is unavailable.

### Balanced Configuration

```text
N = 3
W = 2
R = 2
```

Both reads and writes require a majority of replicas.

```text
W + R = 4 > 3
```

The system can satisfy both quorum requirements with one unavailable replica, assuming the remaining replicas are healthy and the protocol's other requirements are satisfied.

---

## 6. Tunable Consistency in Apache Cassandra

Apache Cassandra allows clients to specify consistency levels for individual read and write operations.

| Consistency Level | Requirement |
|-------------------|-------------|
| ONE | Response from one replica. |
| TWO | Responses from two replicas. |
| THREE | Responses from three replicas. |
| QUORUM | Responses from a majority of replicas across the replication configuration. |
| ALL | Responses from all replicas. |
| LOCAL_ONE | Response from one replica in the local data center. |
| LOCAL_QUORUM | Responses from a majority of replicas in the local data center. |
| EACH_QUORUM | Write acknowledgements from a majority of replicas in each data center. |

For a replication factor of 3 in a single data center:

```text
ONE    = 1 replica
QUORUM = 2 replicas
ALL    = 3 replicas
```

An application can select different consistency levels depending on its requirements.

For example:

```text
Product recommendations:
    Read consistency = ONE

Frequently updated user profile:
    Read consistency  = QUORUM
    Write consistency = QUORUM
```

Higher consistency levels generally increase coordination requirements and reduce the number of failures an operation can tolerate.

However, selecting QUORUM for reads and writes does not automatically make Cassandra's ordinary operations linearizable.

Operations requiring linearizable conditional updates can use lightweight transactions, which use Paxos-based coordination.

---

## 7. Causal Consistency vs. Eventual Consistency

Causal consistency and eventual consistency address different aspects of distributed system behaviour.

| Causal Consistency | Eventual Consistency |
|--------------------|----------------------|
| Focuses on operation ordering. | Focuses on replica convergence. |
| Preserves causal dependencies. | Does not independently guarantee causal ordering. |
| Allows independent operations to be observed in different orders. | Allows temporary replica divergence. |
| Does not independently guarantee eventual convergence. | Guarantees eventual convergence under appropriate assumptions. |

A distributed system can provide both causal consistency and eventual consistency.

Such a system preserves causal dependencies while ensuring replicas eventually converge.

---

## 8. Key Takeaways

- Eventual consistency guarantees eventual replica convergence when updates stop and synchronization succeeds.
- Strong Eventual Consistency additionally guarantees equivalent states at replicas that have incorporated the same set of updates.
- SEC does not imply linearizability or immediate visibility of updates.
- CRDTs provide systematic mechanisms for achieving strong eventual consistency.
- Replica convergence does not necessarily guarantee preservation of every concurrent update.
- Read repair, anti-entropy and hinted handoff help synchronize divergent replicas.
- Tunable consistency allows applications to configure read and write acknowledgement requirements.
- W + R > N guarantees quorum intersection under fixed-membership assumptions, but not linearizability by itself.
- Causal consistency addresses ordering, while eventual consistency addresses convergence.
- Consistency requirements should be selected according to application correctness, latency and availability requirements.