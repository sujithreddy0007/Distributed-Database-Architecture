# Conflict-free Replicated Data Types (CRDTs)

## 1. Introduction

Conflict-free Replicated Data Types (CRDTs) are data structures designed for distributed systems that allow multiple replicas to independently perform updates and eventually converge to equivalent states without requiring centralized coordination for every update.

CRDTs define specific update and merge semantics that allow concurrent modifications to be reconciled automatically.

They are particularly useful in distributed systems that support asynchronous replication, geographically distributed replicas and offline operations.

### Why Do We Need CRDTs?

Consider two replicas maintaining a counter.

```text
Initial State:

Replica A: Counter = 10
Replica B: Counter = 10
```

Both replicas independently receive updates.

```text
Replica A: Increment by 5 -> Counter = 15
Replica B: Increment by 3 -> Counter = 13
```

When the replicas synchronize, selecting either 15 or 13 using Last-Write-Wins would discard one of the increments.

The expected result is:

```text
Counter = 10 + 5 + 3 = 18
```

CRDTs provide data-type-specific mechanisms that allow such concurrent updates to be reconciled correctly.

### Fundamental Properties

- Replicas can independently accept updates.
- Concurrent updates do not require immediate global coordination.
- Conflicts are reconciled using predefined semantics.
- Replicas converge when they incorporate the same updates.
- Temporary replica divergence is allowed.
- Updates can be propagated asynchronously.

CRDTs do not eliminate concurrent modifications. They define deterministic semantics for handling them.

---

## 2. Types of CRDTs

CRDTs are primarily classified into two categories:

```text
                    CRDTs
                      |
          +-----------+-----------+
          |                       |
    State-based              Operation-based
      (CvRDT)                   (CmRDT)
```

| Type | Full Form | Replication Approach |
|------|-----------|----------------------|
| CvRDT | Convergent Replicated Data Type | Replicates and merges replica states |
| CmRDT | Commutative Replicated Data Type | Replicates individual update operations |

Both approaches aim to achieve Strong Eventual Consistency, but they differ in how updates are communicated and incorporated.

---

## 3. State-Based CRDTs (CvRDTs)

State-based CRDTs propagate their internal state to other replicas.

When a replica receives another replica's state, it combines the incoming state with its local state using a deterministic merge function.

### Working Principle

```text
Replica A                     Replica B
    |                             |
Local Update                  Local Update
    |                             |
State A                       State B
    |                             |
    +------- Exchange State ------+
    |                             |
merge(A, B)                   merge(B, A)
    |                             |
Equivalent State              Equivalent State
```

The merge operation must satisfy:

- Commutativity.
- Associativity.
- Idempotency.

### Mathematical Foundation

State-based CRDTs are based on a mathematical structure called a join-semilattice.

A join-semilattice provides:

- A partial ordering between states.
- A least upper bound for any pair of states.
- A merge operation that combines states into their least upper bound.

Local updates must be inflationary with respect to this partial order, meaning that the internal state progresses monotonically.

This does not mean that the application-visible value can never decrease. For example, a PN-Counter can decrease while its internal state continues growing monotonically.

### Example: Grow-Only Set

```text
Replica A: {Laptop, Mouse}

Replica B: {Laptop, Keyboard}
```

The merge operation is set union.

```text
merge(A, B) = A union B

Result:

{Laptop, Mouse, Keyboard}
```

Repeatedly merging the same state does not change the result.

### Advantages

- Handles duplicate state deliveries naturally.
- Supports out-of-order state delivery.
- Does not require exactly-once state delivery.
- Relatively simple synchronization mechanism.

### Limitations

- Transmitting complete states can consume significant bandwidth.
- Internal metadata may grow over time.
- Large states can increase merge costs.

Delta-state CRDTs address some of these limitations by transmitting smaller mergeable state fragments instead of complete states.

---

## 4. Operation-Based CRDTs (CmRDTs)

Operation-based CRDTs propagate individual update operations rather than complete replica states.

When a replica performs an update, it communicates the corresponding operation to other replicas.

### Working Principle

```text
Replica A                     Replica B
    |                             |
Increment(5)                  Increment(3)
    |                             |
    +----- Exchange Operations ---+
    |                             |
Apply Increment(3)            Apply Increment(5)
    |                             |
Counter = 8                   Counter = 8
```

Concurrent operations must commute so that their relative execution order does not affect the final result.

### Example

Consider two replicas maintaining a counter initially equal to 0.

```text
Operation A: Increment(5)

Operation B: Increment(3)
```

Replica A applies:

```text
0 + 5 + 3 = 8
```

Replica B applies:

```text
0 + 3 + 5 = 8
```

Both replicas converge despite applying concurrent operations in different orders.

### Delivery Requirements

Traditional operation-based CRDTs generally require:

- Reliable eventual delivery of operations.
- Causal delivery where required by the data type.
- Exactly-once application of operations, or mechanisms that safely handle duplicates.

Consider an increment operation:

```text
Increment(5)
```

Applying it twice produces a different result:

```text
0 + 5     = 5

0 + 5 + 5 = 10
```

Therefore, increment operations are not inherently idempotent.

Duplicate operation delivery must be handled using deduplication, unique operation identifiers or idempotent operation semantics.

### Advantages

- Smaller replication messages.
- Avoids repeatedly transmitting complete replica states.
- Suitable for frequently updated data structures.

### Limitations

- More demanding operation delivery requirements.
- May require causal ordering and duplicate detection.
- Missing operations must eventually be recovered.

---

## 5. State-Based vs. Operation-Based CRDTs

| Property | State-Based CRDTs | Operation-Based CRDTs |
|----------|-------------------|-----------------------|
| Replicated information | Complete state or state fragments | Individual operations |
| Reconciliation | State merge | Operation application |
| Fundamental requirement | Merge forms a join-semilattice | Concurrent operations commute |
| Duplicate delivery | Naturally handled by idempotent merge | May require deduplication |
| Out-of-order delivery | Generally supported | Subject to causal delivery requirements |
| Network overhead | Potentially higher | Generally smaller per update |
| Delivery requirements | Eventual state dissemination | Reliable operation dissemination |

Both approaches can achieve Strong Eventual Consistency when their respective requirements are satisfied.

---

## 6. Commutativity, Associativity and Idempotency

These mathematical properties are fundamental to understanding how state-based CRDTs achieve deterministic convergence.

### 6.1 Commutativity

The order of merging two states does not affect the result.

```text
merge(A, B) = merge(B, A)
```

Example using set union:

```text
A = {1, 2}
B = {2, 3}

A union B = {1, 2, 3}

B union A = {1, 2, 3}
```

Commutativity allows replicas to receive states in different orders.

### 6.2 Associativity

The grouping of merge operations does not affect the result.

```text
merge(merge(A, B), C) = merge(A, merge(B, C))
```

Example:

```text
A = {1}
B = {2}
C = {3}

(A union B) union C = {1, 2, 3}

A union (B union C) = {1, 2, 3}
```

Associativity allows replicas to merge states through different synchronization paths.

### 6.3 Idempotency

Repeatedly merging the same state does not change the result.

```text
merge(A, A) = A
```

Example:

```text
A = {1, 2, 3}

A union A = {1, 2, 3}
```

Idempotency allows state-based CRDTs to tolerate duplicate state deliveries.

### Importance in Distributed Systems

| Property | Problem Addressed |
|----------|-------------------|
| Commutativity | Different message arrival orders |
| Associativity | Different synchronization paths and grouping |
| Idempotency | Duplicate state deliveries |

These three properties characterize the merge operation of state-based CRDTs.

Operation-based CRDTs primarily require concurrent operations to commute, together with appropriate delivery guarantees. Their individual update operations do not necessarily need to be idempotent.

---

## 7. G-Counter (Grow-Only Counter)

A G-Counter is a CRDT that supports increment operations but does not support decrements.

Instead of maintaining a single counter, each replica maintains a vector of counters, with one component for each participating replica.

Each replica can increment only its own component.

### Initial State

Consider three replicas A, B and C.

```text
Vector Format: [A, B, C]

Replica A: [0, 0, 0]
Replica B: [0, 0, 0]
Replica C: [0, 0, 0]
```

### Independent Updates

```text
Replica A increments by 5:

A: [5, 0, 0]

Replica B increments by 3:

B: [0, 3, 0]

Replica C increments by 2:

C: [0, 0, 2]
```

### Merge Operation

The merge function selects the component-wise maximum.

```text
merge(A, B):

max([5, 0, 0], [0, 3, 0])

Result: [5, 3, 0]
```

Merge with Replica C:

```text
max([5, 3, 0], [0, 0, 2])

Result: [5, 3, 2]
```

The application-visible counter value is the sum of all components.

```text
Counter = 5 + 3 + 2

Counter = 10
```

After synchronization:

```text
Replica A: [5, 3, 2]
Replica B: [5, 3, 2]
Replica C: [5, 3, 2]
```

### Why Use Maximum Instead of Addition?

Suppose a replica receives the same state multiple times.

```text
Local State:    [5, 3, 2]
Received State: [5, 3, 2]
```

Using addition would incorrectly double the counters.

Using component-wise maximum:

```text
max([5, 3, 2], [5, 3, 2])

Result: [5, 3, 2]
```

This makes the merge operation idempotent.

### Operations

```text
increment(replica, amount):
    state[replica] += amount

merge(local, remote):
    For every component i:
        local[i] = max(local[i], remote[i])

value():
    return sum(state)
```

The increment amount must be non-negative.

### Use Cases

- Page view counters.
- Event counters.
- Download statistics.
- Distributed metrics.

---

## 8. PN-Counter (Positive-Negative Counter)

A PN-Counter extends the G-Counter to support both increments and decrements.

It maintains two independent G-Counters:

```text
P = Positive counter
N = Negative counter
```

The application-visible value is:

```text
Counter Value = sum(P) - sum(N)
```

### Example

Consider two replicas A and B.

```text
Initial State:

P = [0, 0]
N = [0, 0]
```

Replica A performs an increment of 10 and a decrement of 2.

```text
Replica A:

P = [10, 0]
N = [2, 0]

Value = 10 - 2 = 8
```

Replica B performs an increment of 5 and a decrement of 3.

```text
Replica B:

P = [0, 5]
N = [0, 3]

Value = 5 - 3 = 2
```

During synchronization, both counters are merged independently using component-wise maximum.

```text
Merged P = [10, 5]

Merged N = [2, 3]
```

The final value is:

```text
Value = (10 + 5) - (2 + 3)

Value = 15 - 5

Value = 10
```

### Operations

```text
increment(replica, amount):
    P[replica] += amount

decrement(replica, amount):
    N[replica] += amount

merge(local, remote):
    Merge P using component-wise maximum.
    Merge N using component-wise maximum.

value():
    return sum(P) - sum(N)
```

Although the application-visible counter can decrease, both internal G-Counters grow monotonically.

### Use Cases

- Distributed upvote/downvote counters.
- Collaborative counters.
- Distributed statistics involving additions and subtractions.

A PN-Counter does not independently enforce constraints such as preventing a counter from becoming negative. Such invariants require additional mechanisms.

---

## 9. G-Set (Grow-Only Set)

A G-Set is a CRDT that supports adding elements but does not support removing elements.

The merge operation is set union.

### Example

```text
Initial State:

Replica A: {}
Replica B: {}
```

Independent updates:

```text
Replica A adds Laptop and Mouse.

A = {Laptop, Mouse}

Replica B adds Keyboard and Monitor.

B = {Keyboard, Monitor}
```

Merge:

```text
A union B

Result:

{Laptop, Mouse, Keyboard, Monitor}
```

Both replicas eventually contain the same set.

### Operations

```text
add(element):
    state = state union {element}

merge(local, remote):
    return local union remote

contains(element):
    return element in state
```

Set union satisfies commutativity, associativity and idempotency.

### Limitation

Elements cannot be removed because merging with a replica that still contains a removed element would reintroduce it.

Supporting removals requires additional metadata and conflict resolution semantics.

### Use Cases

- Collections of unique identifiers.
- Distributed tags that are never removed.
- Tracking completed events.
- Append-only membership information.

---

## 10. OR-Set (Observed-Remove Set)

An OR-Set is a CRDT that supports both adding and removing elements while correctly handling concurrent operations.

Each add operation associates the element with a unique identifier called a tag.

```text
Add(element, unique_tag)
```

A remove operation removes only the tags that the replica has already observed for that element.

This allows the system to distinguish different additions of the same element.

### Why Is a Normal Set Insufficient?

Consider two replicas initially containing Laptop.

```text
Replica A: {Laptop}
Replica B: {Laptop}
```

Replica A removes Laptop while Replica B independently adds Laptop.

Without additional metadata, the system cannot determine whether the removal should also remove the concurrent addition.

OR-Sets resolve this ambiguity using unique tags.

### Example

Initially, both replicas contain:

```text
Laptop with tag t1

Replica A: {(Laptop, t1)}
Replica B: {(Laptop, t1)}
```

Replica A removes Laptop.

```text
Remove observed tag t1.
```

Meanwhile, Replica B independently adds Laptop again.

```text
Add(Laptop, t2)

Replica B:

{(Laptop, t1), (Laptop, t2)}
```

When the replicas synchronize:

```text
Known additions:

{(Laptop, t1), (Laptop, t2)}

Known removals:

{t1}
```

The tag t1 is removed, but t2 remains because Replica A had not observed it when performing the removal.

```text
Final State:

{(Laptop, t2)}

Application-visible Set:

{Laptop}
```

The concurrent addition survives.

This is known as add-wins semantics.

### Simplified State-Based OR-Set

A conceptual implementation maintains two collections:

```text
A = Set of tagged additions

T = Set of removed tags (tombstones)
```

An element exists if it has at least one addition tag that is not present in T.

```text
add(element):
    Generate a unique tag.
    Add (element, tag) to A.

remove(element):
    Find all currently observed live tags for the element.
    Add those tags to T.

merge(local, remote):
    A = local.A union remote.A
    T = local.T union remote.T

contains(element):
    Return true if at least one addition tag
    for the element is not present in T.
```

### Limitations

- Requires unique identifiers for additions.
- Removal metadata can grow over time.
- Tombstone garbage collection requires knowledge that old additions cannot be reintroduced.

Optimized OR-Set implementations use causal metadata to reduce storage overhead.

### Use Cases

- Distributed shopping carts.
- Collaborative task lists.
- Distributed tag management.
- Collaborative document metadata.

---

## 11. Comparison of CRDT Examples

| CRDT | Supported Operations | Internal State | Merge Function |
|------|----------------------|----------------|----------------|
| G-Counter | Increment | Vector of counters | Component-wise maximum |
| PN-Counter | Increment, decrement | Two G-Counters | Component-wise maximum |
| G-Set | Add | Set of elements | Set union |
| OR-Set | Add, remove | Tagged additions and removal metadata | Merge causal state or union in the simplified implementation |

Each CRDT defines conflict resolution semantics appropriate for its data type.

There is no universal merge function suitable for every application.

---

## 12. Role of CRDTs in Strong Eventual Consistency

Strong Eventual Consistency (SEC) guarantees that replicas that have incorporated the same set of updates reach equivalent states.

CRDTs achieve this through deterministic merge functions or commutative concurrent operations.

### Fundamental Properties of SEC

1. Eventual Delivery: Updates eventually reach all correct replicas.
2. Strong Convergence: Replicas incorporating the same updates have equivalent states.
3. Termination: Operations complete in a finite number of steps under the model's assumptions.

### Example

Consider three replicas receiving independent updates to a G-Counter.

```text
Operation A: Increment by 5

Operation B: Increment by 3

Operation C: Increment by 2
```

The replicas incorporate these updates in different orders.

```text
Replica R1:

A -> B -> C

Replica R2:

B -> C -> A

Replica R3:

C -> A -> B
```

Using the G-Counter merge semantics, all replicas eventually reach:

```text
State = [5, 3, 2]

Counter = 10
```

Once all replicas have incorporated the same updates, they have equivalent states without requiring agreement on a global operation order.

### CRDTs and Network Partitions

During a network partition, replicas can continue accepting supported local updates independently.

```text
Replica A                  Replica B
    |                          |
Local Updates              Local Updates
    |                          |
    +---- Network Partition --+
```

After communication is restored:

```text
Exchange States or Operations
              |
              v
Apply CRDT Reconciliation Rules
              |
              v
Equivalent Replica States
```

CRDTs therefore support highly available replicated data structures without requiring consensus for every update.

However, they do not guarantee:

- Linearizability.
- Immediate visibility of remote updates.
- Global transaction atomicity.
- Preservation of arbitrary application-level invariants.
- Causal consistency unless the required causal guarantees are also implemented.

For example, a standard PN-Counter cannot independently prevent overselling inventory during a network partition.

CRDTs guarantee convergence according to their defined semantics, not arbitrary business correctness.

---

## 13. CRDTs vs. Last-Write-Wins

| Property | CRDTs | Conventional LWW |
|----------|-------|------------------|
| Conflict resolution | Data-type-specific semantics | Selects a winning version |
| Concurrent update preservation | Depends on CRDT semantics | Competing versions may be discarded |
| Replica convergence | Deterministic under required assumptions | Deterministic with consistent ordering and tie-breaking |
| Timestamp dependency | Not necessarily required | Commonly timestamp-based |
| Metadata overhead | Depends on data type | Generally lower |

LWW and CRDTs are not mutually exclusive concepts.

An LWW-Register is itself a type of CRDT when its merge operation deterministically selects the maximum version according to a consistent total ordering.

The important distinction is that different CRDTs provide different conflict resolution semantics.

For example, a G-Counter preserves concurrent increments, whereas an LWW-Register selects a single winning value.

---

## 14. Key Takeaways

- CRDTs allow independently updated replicas to converge using predefined reconciliation semantics.
- State-based CRDTs exchange states and use merge functions based on join-semilattices.
- Operation-based CRDTs exchange operations and require concurrent operations to commute.
- Commutativity, associativity and idempotency are fundamental properties of state-based CRDT merges.
- G-Counters use component-wise maximum to preserve concurrent increments.
- PN-Counters use two G-Counters to support increments and decrements.
- G-Sets support additions and merge using set union.
- OR-Sets support additions and removals using unique tags and observed-remove semantics.
- CRDTs provide a systematic approach to achieving Strong Eventual Consistency.
- Strong Eventual Consistency does not imply linearizability.
- CRDTs guarantee convergence according to their data-type semantics, but do not automatically enforce application-level invariants.