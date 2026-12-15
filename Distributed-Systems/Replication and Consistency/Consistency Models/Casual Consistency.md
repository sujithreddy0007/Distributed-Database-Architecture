# Causal Consistency

## 1. Introduction

Causal consistency is a consistency model that guarantees that causally related operations are observed in the same causal order by all processes.

However, operations that are causally independent may be observed in different orders by different processes.

Unlike linearizability and sequential consistency, causal consistency does not require a single global total order of all operations.

### Fundamental Properties

- Causally related operations must preserve their ordering.
- Causally independent operations may be observed in different orders.
- Each process's program order is preserved.
- Real-time ordering across different processes is not mandatory.
- Causal dependencies establish a partial order of operations.

## 2. Understanding Causality

Two operations are causally related when one operation influences or establishes a dependency on another operation.

Causal relationships are represented using the happens-before relationship.

```text
A -> B
```

This means operation A causally precedes operation B.

Causal relationships are established through three fundamental rules.

### Program Order

Operations performed sequentially by the same process are causally ordered.

```text
P1:
    W(X, 100)
    W(Y, 200)
```

Therefore:

```text
W(X, 100) -> W(Y, 200)
```

### Communication and Read Dependencies

When a process observes the result of another process's operation and performs a subsequent operation, a causal dependency is established.

```text
P1: W(X, 100)
         |
         v
P2: R(X) -> 100
    W(Y, 200)
```

The write to Y causally depends on the write to X.

```text
W(X, 100) -> R(X) -> W(Y, 200)
```

### Transitivity

If A causally precedes B and B causally precedes C, then A causally precedes C.

```text
A -> B
B -> C

Therefore:

A -> C
```

## 3. Practical Example of Causal Consistency

Consider a distributed social media application.

```text
User A: Creates a post.

User B: Reads the post.
        Writes a comment on the post.

User C: Views the post and its comment.
```

The causal relationship is:

```text
Create Post
     |
     v
Read Post
     |
     v
Create Comment
```

The comment causally depends on the creation of the post.

A causally consistent system must not expose the comment to User C without making its causal predecessor, the post, visible.

### Valid Observation

```text
1. Post becomes visible.
2. Comment becomes visible.
```

### Invalid Observation

```text
1. Comment becomes visible.
2. Post becomes visible.
```

Causal consistency ensures that dependent operations become visible in a meaningful order, even when replication occurs asynchronously.

## 4. Causally Independent Operations

Operations are causally independent when neither operation happens before the other.

Consider two processes performing independent writes:

```text
P1: W(X, 100)

P2: W(Y, 200)
```

Neither process has observed or established a dependency on the other's operation.

Therefore, these operations are causally concurrent.

Different processes may observe them in different orders.

```text
Process P3 observes:

W(X, 100) -> W(Y, 200)

Process P4 observes:

W(Y, 200) -> W(X, 100)
```

Both observations are valid under causal consistency.

Unlike sequential consistency, causal consistency does not require all processes to agree on the ordering of causally independent operations.

Causal concurrency does not necessarily mean that operations execute simultaneously in physical time. It means that no causal relationship exists between them.

## 5. Partial Ordering

Causal consistency establishes a partial order rather than requiring a global total order.

Consider the following operations:

```text
        A
       / \
      B   C
       \ /
        D
```

The causal relationships are:

```text
A -> B
A -> C
B -> D
C -> D
A -> D
```

However, B and C are causally independent.

Therefore, both of the following observation orders are valid:

```text
A -> B -> C -> D

A -> C -> B -> D
```

The system preserves all causal dependencies while allowing flexibility in the ordering of independent operations.

## 6. Causal Consistency in Replicated Systems

Consider three replicas, R1, R2 and R3.

```text
R1: W(X, 100)          [Operation A]

R2: Reads X = 100
    W(Y, 200)          [Operation B]
```

Operation B causally depends on operation A.

Due to network delays, R3 may receive the operations in the following order:

```text
R3 receives Operation B.
R3 receives Operation A later.
```

Applying and exposing B immediately could violate causal consistency.

Instead, R3 can follow this approach:

```text
Receive Operation B
        |
        v
Check causal dependencies
        |
        v
Operation A is missing
        |
        v
Buffer Operation B
        |
        v
Receive and apply Operation A
        |
        v
Apply Operation B
```

The replica ensures that dependent operations become visible only after their causal predecessors are available.

This is known as causal delivery.

## 7. Tracking Causal Dependencies

Distributed systems cannot reliably establish causality using physical timestamps alone because clocks may not be perfectly synchronized across nodes.

Common mechanisms for tracking causal relationships include:

- Lamport logical clocks.
- Vector clocks.
- Version vectors.
- Dependency metadata.
- Client causal context.

### Vector Clocks

Vector clocks maintain logical counters associated with participating processes or replicas.

They help determine whether two events are causally related or concurrent.

Consider two replicas, A and B.

```text
Operation X: [1, 0]

Operation Y: [1, 1]
```

Operation Y includes the causal history of operation X.

Therefore:

```text
X -> Y
```

Now consider:

```text
Operation X: [1, 0]

Operation Z: [0, 1]
```

Neither vector dominates the other.

Therefore, X and Z are causally concurrent.

Vector clocks help detect causal dependencies and conflicting histories. However, they do not independently enforce causal consistency.

The replication protocol must use this information to control operation visibility and resolve conflicts where necessary.

## 8. Causal Consistency vs. Sequential Consistency

Consider X = 0 and Y = 0 initially.

Two processes perform independent writes:

```text
P1: W(X, 100)

P2: W(Y, 200)
```

Two other processes perform reads:

```text
P3:
    R(X) -> 100
    R(Y) -> 0

P4:
    R(Y) -> 200
    R(X) -> 0
```

P3's observations imply the following ordering:

```text
W(X, 100) -> W(Y, 200)
```

P4's observations imply the opposite ordering:

```text
W(Y, 200) -> W(X, 100)
```

Under sequential consistency, these observations are invalid because no single global sequential history can explain both results.

Under causal consistency, these observations are valid because the two writes are causally independent.

This demonstrates that sequential consistency is stronger than causal consistency.

## 9. Comparison of Consistency Models

| Property | Linearizability | Sequential Consistency | Causal Consistency |
|----------|-----------------|------------------------|--------------------|
| Global total order | Required | Required | Not required |
| Program order | Preserved | Preserved | Preserved |
| Real-time order | Preserved | Not required | Not required |
| Causal order | Preserved | Preserved | Preserved |
| Different observation orders for independent writes | Not allowed if they contradict the common history | Not allowed if they contradict the common history | Allowed |
| Stale reads | Not allowed after a completed write | May be allowed | May be allowed |
| Coordination requirements | Generally higher | Depends on implementation | Generally more flexible |

Under standard read/write consistency definitions:

```text
Linearizability
       |
       v
Sequential Consistency
       |
       v
Causal Consistency
```

Every linearizable history is sequentially consistent, and every sequentially consistent history is causally consistent.

However, the reverse relationships do not necessarily hold.

## 10. Cost and Trade-offs

Causal consistency avoids the requirement to establish a global total order for all operations.

This can reduce unnecessary coordination between distributed nodes.

### Advantages

- Supports asynchronous replication.
- Allows independent operations to execute without global ordering.
- Preserves meaningful relationships between dependent operations.
- Can reduce coordination overhead and latency.
- Supports geographically distributed applications.

### Limitations

- Requires tracking causal dependencies.
- Dependency metadata can grow as the system scales.
- Operations may need to wait for missing causal predecessors.
- Concurrent writes may require conflict resolution.
- Does not guarantee that reads observe the latest completed write.
- Does not independently guarantee eventual replica convergence.

Causal consistency provides ordering guarantees, whereas eventual consistency provides convergence guarantees. A distributed system can combine both properties.

## 11. Practical Applications

Causal consistency is useful in applications where preserving relationships between operations is more important than immediately observing the latest global state.

Examples include:

- Social media posts and comments.
- Distributed messaging applications.
- Collaborative editing systems.
- Distributed shopping carts.
- Geographically replicated databases.
- Distributed content management systems.

## 12. Key Takeaways

- Causal consistency preserves the ordering of causally related operations.
- Causally independent operations may be observed in different orders.
- It establishes a partial order rather than requiring a global total order.
- Causal relationships arise through program order, communication and transitivity.
- Vector clocks help identify causal dependencies and concurrent operations.
- Sequential consistency is stronger than causal consistency.
- Causal consistency reduces unnecessary global coordination while preserving meaningful operation dependencies.
- Causal ordering alone does not guarantee conflict resolution or replica convergence.