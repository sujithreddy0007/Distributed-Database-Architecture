# Causal Ordering and Version Tracking

In distributed systems, multiple replicas can independently process operations. Network delays, asynchronous replication and concurrent writes can cause replicas to observe operations in different orders.

Causal ordering and version tracking help distributed systems identify dependencies between operations, detect conflicting versions and maintain consistency without relying entirely on synchronized physical clocks.

## 1. Logical Clocks

Logical clocks are mechanisms used to establish the logical ordering of events in distributed systems without depending on physical time.

Physical clocks alone are insufficient because:

- Clocks across different machines may not be synchronized.
- Network delays are unpredictable.
- Physical timestamps do not reliably represent causal relationships.

### Lamport Logical Clocks

Lamport clocks assign a logical counter to each process.

Each process maintains its own counter and follows these rules:

1. Increment the counter before performing a local event.
2. Attach the current counter value when sending a message.
3. When receiving a message, update the local counter using:

```text
Local Clock = max(Local Clock, Received Clock) + 1
```

### Example

```text
Process P1                    Process P2

Clock = 0                     Clock = 0

Event A: Clock = 1
Event B: Clock = 2
          |
          | Message (2)
          v
                              Receive Message
                              Clock = max(0, 2) + 1
                              Clock = 3

                              Event C: Clock = 4
```

The logical timestamps reflect the causal ordering of these events.

### Limitation

If event A happens before event B:

```text
A -> B implies L(A) < L(B)
```

However, the reverse is not necessarily true.

```text
L(A) < L(B) does not imply A -> B
```

Two causally independent events may have different logical timestamps.

Therefore, Lamport clocks cannot reliably distinguish causally related events from concurrent events.

Vector clocks address this limitation.

---

## 2. Vector Clocks

A vector clock maintains a collection of logical counters, with each counter corresponding to a participating process.

Unlike Lamport clocks, vector clocks can distinguish causal relationships from concurrent events.

Consider three processes A, B and C.

```text
Vector Clock = [A, B, C]
```

Initially:

```text
Process A: [0, 0, 0]
Process B: [0, 0, 0]
Process C: [0, 0, 0]
```

### Vector Clock Rules

1. Before a local event, increment the process's own counter.
2. When sending a message, attach the current vector clock.
3. When receiving a message:
   - Merge both vectors using the component-wise maximum.
   - Increment the receiving process's own counter.

### Example

Process A performs an event:

```text
A: [1, 0, 0]
```

Process A sends a message to B:

```text
A increments its counter:

A: [2, 0, 0]
```

Process B receives the message:

```text
B's current vector: [0, 0, 0]
Received vector:    [2, 0, 0]

Component-wise maximum:

[2, 0, 0]

Increment B's counter:

B: [2, 1, 0]
```

Process B now has knowledge of the causal history received from A.

### Comparing Vector Clocks

Given two vector clocks V1 and V2, V1 causally precedes V2 if:

- Every component of V1 is less than or equal to the corresponding component of V2.
- At least one component of V1 is strictly smaller.

```text
V1 = [2, 1, 0]
V2 = [2, 3, 1]

V1 < V2

Therefore:

V1 causally precedes V2.
```

If neither vector dominates the other, the events are concurrent.

```text
V1 = [3, 1, 0]
V2 = [2, 4, 0]

V1[A] > V2[A]
V1[B] < V2[B]

Neither vector dominates the other.

Therefore:

V1 and V2 are causally concurrent.
```

| Vector Comparison | Relationship |
|-------------------|--------------|
| V1 < V2 | V1 causally precedes V2 |
| V1 > V2 | V2 causally precedes V1 |
| V1 = V2 | Equal logical timestamps |
| Neither dominates | Concurrent events |

### Vector Clocks vs. Version Vectors

Vector clocks generally track causal relationships between process events.

Version vectors apply a similar mechanism to track the causal histories of replicated data versions.

Version vectors typically increment counters when new versions are created rather than for every communication event.

They are particularly useful in distributed databases for identifying obsolete versions and detecting conflicting updates.

---

## 3. Causal Dependencies

A causal dependency exists when one operation depends on the effects or knowledge of another operation.

Causal relationships arise through:

- Program order.
- Communication between processes.
- Reading the results of previous writes.
- Transitivity of existing dependencies.

### Example

```text
P1: W(X, 100)        [Operation A]
         |
         v
P2: R(X) -> 100
    W(Y, 200)        [Operation B]
         |
         v
P3: R(Y) -> 200
    W(Z, 300)        [Operation C]
```

The causal ordering is:

```text
A -> B -> C
```

By transitivity:

```text
A -> C
```

Operation C indirectly depends on operation A.

### Handling Out-of-Order Messages

Suppose another replica receives the operations in the following order:

```text
Received: C, B, A

Required causal order: A -> B -> C
```

The replica can buffer C and B until their missing causal predecessors become available.

```text
Receive C -> Buffer C
Receive B -> Buffer B
Receive A -> Apply A
          -> Apply B
          -> Apply C
```

This ensures causal dependencies are preserved despite out-of-order message delivery.

Vector clocks and dependency metadata help identify these missing dependencies.

However, tracking dependencies alone does not guarantee causal consistency. The replication protocol must enforce the required visibility ordering.

---

## 4. Concurrent Writes

Concurrent writes occur when multiple processes independently update data without observing each other's updates.

Concurrent operations do not necessarily execute at the same physical time. They are concurrent because no causal ordering exists between them.

### Example

Consider three replicas A, B and C storing:

```text
X = 10
Version Vector = [0, 0, 0]
```

Replica A independently updates X:

```text
A:
    X = 20
    Version = [1, 0, 0]
```

Replica B independently updates X without observing A's write:

```text
B:
    X = 30
    Version = [0, 1, 0]
```

Comparing their version vectors:

```text
[1, 0, 0] and [0, 1, 0]
```

Neither version dominates the other.

Therefore, these are concurrent writes to the same object.

The system cannot determine which version supersedes the other using causal ordering alone.

A conflict resolution mechanism is required.

Concurrent writes to independent objects do not necessarily create conflicts.

---

## 5. Divergent Version Histories

Divergent version histories occur when replicas independently create new versions from a common previous version.

Consider an object with the following history:

```text
Version 1
    |
Version 5
    |
    +----------+
    |          |
Version 7   Version 3
    |
Version 8
```

Both branches originate from Version 5.

Version 8 includes the history of Version 7, but it does not necessarily include the history of Version 3.

The version numbers here are illustrative identifiers, not indicators of causal ordering.

### Practical Example

```text
Common version:

X = 10
Version = [1, 0, 0]
```

Replica A creates two subsequent versions:

```text
X = 20, Version = [2, 0, 0]
X = 40, Version = [3, 0, 0]
```

Meanwhile, Replica B independently updates the common version:

```text
X = 30, Version = [1, 1, 0]
```

The resulting histories are:

```text
             X = 10
            [1,0,0]
             /    \
            /      \
       X = 20    X = 30
       [2,0,0]   [1,1,0]
           |
       X = 40
       [3,0,0]
```

Comparing the latest versions:

```text
[3, 0, 0] and [1, 1, 0]
```

Neither vector dominates the other.

Although Replica A has performed more updates, its latest version does not include Replica B's update.

Therefore, the two versions represent divergent causal histories.

---

## 6. Conflict Detection and Conflict Resolution

Conflict detection and conflict resolution are two separate responsibilities in distributed replication.

### Conflict Detection

Conflict detection determines whether incoming versions are obsolete, causally newer or concurrent.

Consider a replica storing:

```text
X = 20
Version = [1, 0, 0]
```

It receives different versions of X.

| Incoming Version | Relationship | Possible Action |
|------------------|--------------|-----------------|
| [0, 0, 0] | Older version | Discard incoming version |
| [1, 0, 0] | Equal version | Treat as duplicate if version identity matches |
| [1, 1, 0] | Causally newer | Replace existing version |
| [0, 1, 0] | Concurrent | Preserve or resolve conflicting versions |

Version vectors allow the system to detect conflicts without relying on physical timestamps.

### Conflict Resolution

Conflict resolution determines how concurrent versions should be reconciled.

Common approaches include:

- Last-Write-Wins (LWW).
- Application-level reconciliation.
- Preserving multiple conflicting versions (siblings).
- Conflict-free Replicated Data Types (CRDTs).

### Application-Level Reconciliation Example

Consider a distributed shopping cart.

```text
Initial cart:

{Laptop}
```

Two replicas independently receive updates:

```text
Replica A: Add Mouse
Replica B: Add Keyboard
```

The resulting versions are:

```text
Replica A: {Laptop, Mouse}
Replica B: {Laptop, Keyboard}
```

Instead of discarding either version, application-level reconciliation can merge the additions:

```text
Resolved cart:

{Laptop, Mouse, Keyboard}
```

Simple set union works for this example because both operations are additions. Supporting removals requires additional conflict-handling semantics.

### Updating the Version Vector After Reconciliation

Suppose Replica C reconciles two conflicting versions:

```text
Version A: [1, 0, 0]
Version B: [0, 1, 0]
```

First, merge their causal histories:

```text
max([1, 0, 0], [0, 1, 0])

Result: [1, 1, 0]
```

Replica C then creates a new reconciled version by incrementing its own counter:

```text
Resolved Version: [1, 1, 1]
```

The resolved version causally dominates both previous versions.

```text
[1, 0, 0] ---\
              >--- [1, 1, 1]
[0, 1, 0] ---/
```

The new version represents a reconciliation of both causal histories.

Version vectors identify the conflict, but the application or replication protocol determines how the actual values are merged.

---

## 7. Last-Write-Wins (LWW)

Last-Write-Wins is a conflict resolution strategy that selects the version with the highest timestamp or ordering identifier and discards competing versions.

### Example

Two replicas independently update the same object:

```text
Replica A:
    X = 100
    Timestamp = 10:00:01

Replica B:
    X = 200
    Timestamp = 10:00:03
```

Using timestamp-based LWW:

```text
10:00:03 > 10:00:01

Resolved value:

X = 200
```

The version with the greater timestamp wins.

A deterministic tie-breaking mechanism, such as a replica identifier, may be required when timestamps are equal.

### Problems with Physical Clock-Based LWW

Physical clocks across distributed nodes may not be synchronized.

Consider:

```text
Replica A:
    Actual write time: 10:00:01
    Recorded time:     10:00:10
    Value:             100

Replica B:
    Actual write time: 10:00:05
    Recorded time:     10:00:05
    Value:             200
```

Although Replica B performed the later write in physical time, Replica A has the greater recorded timestamp.

LWW selects:

```text
X = 100
```

The actual later update is discarded because of clock skew.

Logical timestamps or hybrid logical clocks can reduce certain timestamp-ordering problems, but they do not eliminate the fundamental possibility of losing concurrent updates under LWW.

### Advantages

- Simple conflict resolution mechanism.
- Low reconciliation overhead.
- Deterministic resolution when a common ordering and tie-breaking rule are used.
- Supports replica convergence when all updates are eventually delivered.

### Limitations

- Concurrent updates may be silently discarded.
- Physical clock skew can cause incorrect timestamp-based ordering.
- Does not merge the effects of concurrent operations.
- Does not independently guarantee causal consistency or linearizability.

Apache Cassandra uses timestamp-based last-write-wins reconciliation for conflicting values.

LWW is suitable when overwriting competing updates is acceptable, but it can be problematic for applications where every update must be preserved.

---

## 8. Logical Clocks vs. Vector Clocks

| Property | Lamport Logical Clocks | Vector Clocks |
|----------|------------------------|---------------|
| Representation | Single logical counter | Vector of logical counters |
| Preserves causal ordering | Yes | Yes |
| Detects causal relationships precisely | No | Yes, under standard event-tracking assumptions |
| Detects concurrent events | No | Yes |
| Metadata overhead | O(1) | O(N) |
| Scalability | Simpler metadata management | Metadata grows with tracked participants |
| Common applications | Logical event ordering | Causal tracking and conflict detection |

Here, N represents the number of tracked participants.

Lamport clocks can establish an ordering consistent with causality, whereas vector clocks can represent the causal relationships themselves.

---

## 9. Overall Replication Flow

A version-vector-based replication system may follow this process:

```text
Client Write
     |
     v
Create New Data Version
     |
     v
Update Version Vector
     |
     v
Replicate Data and Metadata
     |
     v
Compare Incoming and Local Versions
     |
     +-- Older Version ------> Discard
     |
     +-- Equal Version ------> Handle Duplicate
     |
     +-- Newer Version ------> Apply When Dependencies Are Satisfied
     |
     +-- Concurrent Version -> Conflict Resolution
                                      |
                                      v
                              Reconciled Version
                                      |
                                      v
                              Replicate New Version
```

This is a conceptual flow. Actual behaviour depends on the replication protocol and its consistency guarantees.

---

## 10. Key Takeaways

- Logical clocks establish event ordering without depending on synchronized physical clocks.
- Lamport clocks preserve causal ordering but cannot precisely detect concurrent events.
- Vector clocks represent causal histories and distinguish causally related events from concurrent events.
- Version vectors track causal histories of replicated data versions.
- Causal dependencies establish a partial order between operations.
- Concurrent writes to the same object can produce conflicting versions.
- Divergent version histories occur when replicas independently update a common previous version.
- Conflict detection identifies conflicting versions, while conflict resolution reconciles them.
- Last-Write-Wins provides deterministic conflict resolution but may discard concurrent updates.
- CRDTs provide data-type-specific mechanisms for reconciling concurrent updates and achieving convergence.
- Version tracking alone does not guarantee causal consistency or replica convergence; appropriate replication and reconciliation protocols are also required.