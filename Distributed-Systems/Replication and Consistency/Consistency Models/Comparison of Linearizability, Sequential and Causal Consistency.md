# Comparison of Linearizability, Sequential and Causal Consistency

## 1. Introduction

Linearizability, sequential consistency and causal consistency define how operations performed by multiple processes are ordered and observed in a distributed system.

The fundamental difference between these models is the ordering constraints they impose on operations.

- **Linearizability:** Preserves global sequential ordering and real-time ordering.
- **Sequential Consistency:** Preserves global sequential ordering and individual process order, but not necessarily real-time ordering.
- **Causal Consistency:** Preserves causal relationships without requiring a global total order.

## 2. Consistency Model Hierarchy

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

The hierarchy represents decreasing consistency guarantees and increasing flexibility in operation ordering.

- Every linearizable history is sequentially consistent.
- Every sequentially consistent history is causally consistent.
- The reverse relationships do not necessarily hold.

## 3. Fundamental Comparison

| Property | Linearizability | Sequential Consistency | Causal Consistency |
|----------|-----------------|------------------------|--------------------|
| Global total order | Required | Required | Not required |
| Program order | Preserved | Preserved | Preserved |
| Real-time order | Preserved | Not required | Not required |
| Causal order | Preserved | Preserved | Preserved |
| Stale reads after completed writes | Not allowed | May be allowed | May be allowed |
| Different observation orders for concurrent writes | Not allowed if incompatible with the global history | Not allowed if incompatible with the global history | Allowed |
| Ordering model | Total order | Total order | Causal partial order |
| Composability | Yes | No, in general | Depends on the definition and scope of causal dependencies |
| Coordination overhead | Generally higher | Implementation dependent | Potentially lower |
| Consistency strength | Strongest | Intermediate | Weakest among these three |

## 4. Linearizability vs. Sequential Consistency

Consider X = 0 initially.

```text
Time -------------------------------------->

P1: [ W(X, 100) ]

P2:                     [ R(X) ]
```

P1 completes its write before P2 begins its read.

### Linearizability

The system must preserve real-time ordering.

```text
Global order:

W(X, 100) -> R(X)

Result: R(X) = 100
```

Returning 0 would violate linearizability.

### Sequential Consistency

The system does not necessarily preserve real-time ordering across different processes.

Both of the following logical histories may be valid:

```text
History 1:

W(X, 100) -> R(X)
Result: R(X) = 100

History 2:

R(X) -> W(X, 100)
Result: R(X) = 0
```

Both histories preserve the individual program order of P1 and P2.

Therefore, sequential consistency may permit stale reads even after a write has completed on another process, provided the complete history remains consistent.

**Fundamental difference:** Linearizability requires real-time ordering, whereas sequential consistency does not.

## 5. Sequential Consistency vs. Causal Consistency

Consider X = 0 and Y = 0 initially.

Two processes perform causally independent writes:

```text
P1: W(X, 100)

P2: W(Y, 200)
```

Two other processes perform the following reads:

```text
P3:
    R(X) -> 100
    R(Y) -> 0

P4:
    R(Y) -> 200
    R(X) -> 0
```

### Sequential Consistency

P3's observations imply:

```text
W(X, 100) -> W(Y, 200)
```

P4's observations imply:

```text
W(Y, 200) -> W(X, 100)
```

These ordering requirements contradict each other.

No single global sequential history can explain both observations.

Therefore, this execution violates sequential consistency.

### Causal Consistency

The two writes are causally independent.

Consequently, different processes are allowed to observe them in different orders.

```text
P3 observes: X update before Y update.

P4 observes: Y update before X update.
```

Both observations are valid under causal consistency.

**Fundamental difference:** Sequential consistency requires a single global total order, whereas causal consistency only requires the preservation of causal dependencies.

## 6. Causal Dependencies Across All Three Models

Consider a distributed social media application.

```text
P1: Create Post
          |
          v
P2: Read Post
    Create Comment
```

The creation of the comment causally depends on the creation of the post.

```text
Create Post -> Read Post -> Create Comment
```

All three consistency models preserve this causal relationship.

A process must not observe the creation of the comment without having its causal predecessor available, assuming these dependencies are tracked within the system.

The difference between these models becomes significant when operations are causally independent or when real-time ordering introduces additional constraints.

## 7. Valid and Invalid Histories

| Execution Scenario | Linearizability | Sequential Consistency | Causal Consistency |
|--------------------|-----------------|------------------------|--------------------|
| Read observes the latest completed write | Valid | Valid | Valid |
| Read observes an older version after another process completes a write, with no other ordering constraints | Invalid | Valid | Valid |
| A process reads an older version after reading a newer version, without intervening writes | Invalid | Invalid | Invalid |
| Different processes observe independent writes in incompatible global orders | Invalid | Invalid | Valid |
| A dependent operation becomes visible before its causal predecessor | Invalid | Invalid | Invalid |
| Operations violate individual process order | Invalid | Invalid | Invalid |

## 8. Coordination and Performance Trade-offs

### Linearizability

- Requires strong coordination to preserve real-time ordering.
- Commonly implemented using consensus, leader-based replication or atomic quorum protocols.
- May introduce additional network latency.
- Cannot guarantee availability during all network partitions.

### Sequential Consistency

- Requires operations to fit into a common global sequential order.
- Does not require immediate visibility of completed writes across processes.
- Allows greater flexibility in replication and operation scheduling.
- Still requires coordination or ordering mechanisms to maintain a valid global history.

### Causal Consistency

- Does not require globally ordering causally independent operations.
- Supports asynchronous replication and concurrent updates.
- Requires causal dependency tracking using mechanisms such as vector clocks.
- May require buffering operations until their causal predecessors become available.
- Concurrent writes may require separate conflict resolution mechanisms.

Relaxing consistency guarantees can reduce coordination overhead, but actual latency, throughput and availability depend on the implementation.

## 9. Practical Applications

| Consistency Model | Suitable Use Cases |
|-------------------|--------------------|
| Linearizability | Distributed locks, leader election, atomic counters, conditional inventory updates |
| Sequential Consistency | Shared-memory systems, ordered replicated state, applications requiring a common operation history |
| Causal Consistency | Social media, distributed messaging, collaborative applications, geographically replicated systems |

The choice of consistency model depends on the correctness requirements of the application and its tolerance for stale data, coordination overhead and replication delays.

## 10. Key Takeaways

- Linearizability preserves both global sequential ordering and real-time ordering.
- Sequential consistency preserves global sequential ordering and individual process order without requiring real-time ordering.
- Causal consistency preserves causal dependencies while allowing independent operations to be observed in different orders.
- Both linearizability and sequential consistency require a valid global total order.
- Causal consistency requires only a causal partial order.
- Linearizability is composable, whereas sequential consistency is not composable in general.
- Weaker consistency guarantees provide greater flexibility in operation ordering but may introduce additional application-level responsibilities.

### Final Understanding

```text
Linearizability:
    Global Sequential Order + Real-Time Order

Sequential Consistency:
    Global Sequential Order + Program Order

Causal Consistency:
    Program Order + Causal Dependencies
    (No Global Total Order Required)
```

All three models preserve causal ordering. The fundamental distinction lies in the additional ordering constraints imposed by each model.