# Sequential Consistency

## 1. Introduction

Sequential consistency is a consistency model that guarantees that the result of an execution is equivalent to some sequential ordering of all operations, where the operations of each individual process appear in their original program order.

Unlike linearizability, sequential consistency does not require the preservation of real-time ordering across different processes.

### Fundamental Properties

- All operations must fit into a single valid global sequential order.
- Each process's program order must be preserved.
- Real-time ordering across different processes is not mandatory.
- All observations must be consistent with the same global sequential history.

## 2. Understanding Program Order

Program order represents the sequence in which an individual process performs its operations.

Consider two processes:

```text
Process P1:
    P1.1: W(X, 10)
    P1.2: W(Y, 20)
    P1.3: W(Z, 30)

Process P2:
    P2.1: R(X)
    P2.2: R(Y)
    P2.3: R(Z)
```

Sequential consistency requires the following relationships to be preserved:

```text
P1.1 -> P1.2 -> P1.3

P2.1 -> P2.2 -> P2.3
```

However, operations belonging to different processes can be interleaved in different ways, provided their program order and operation semantics are preserved.

## 3. Global Sequential Ordering

Assume X, Y and Z are initially 0.

One possible sequential history is:

```text
P1.1: W(X, 10)
P1.2: W(Y, 20)
P2.1: R(X) -> 10
P2.2: R(Y) -> 20
P2.3: R(Z) -> 0
P1.3: W(Z, 30)
```

Another possible sequential history is:

```text
P2.1: R(X) -> 0
P1.1: W(X, 10)
P2.2: R(Y) -> 0
P1.2: W(Y, 20)
P1.3: W(Z, 30)
P2.3: R(Z) -> 30
```

Both histories satisfy sequential consistency because:

- The program order of P1 is preserved.
- The program order of P2 is preserved.
- Every read returns the correct value according to its position in the sequential history.

Sequential consistency does not allow each process to independently choose an incompatible global ordering.

There must exist a single valid sequential history that explains all observed results.

## 4. Sequential Consistency and Real-Time Ordering

Consider X = 0 initially.

```text
Time -------------------------------------->

P1: [ Write(X, 100) ]

P2:                       [ Read(X) ]
```

In actual execution, P1 completes its write before P2 begins its read.

Under linearizability:

```text
W(X, 100) -> R(X)

Read(X) = 100
```

However, sequential consistency may permit the following logical ordering:

```text
R(X) -> W(X, 100)

Read(X) = 0
```

Although this ordering differs from the actual real-time execution, it does not violate the program order of either process.

Therefore, sequential consistency can permit stale reads even after a write has completed on another process.

This is permitted only when the complete execution history remains consistent with that ordering.

## 5. Sequential Consistency in Replicated Systems

Consider three replicas:

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

Suppose P1 performs a write through R1:

```text
P1: W(X, 200) -> Completed
```

Another process P2 reads from R2:

```text
P2: R(X) -> 100
```

Sequential consistency may permit this result because the read can logically precede the write in the global sequential history.

However, consider the following consecutive reads by P2:

```text
P2: R(X) from R1 -> 200
P2: R(X) from R2 -> 100
```

Assuming no additional writes, this execution violates sequential consistency.

The first read must logically occur after the write of 200, while the second read must occur before it.

This contradicts the program order of P2.

Therefore, sequential consistency permits stale reads but does not permit arbitrary inconsistencies.

## 6. All Processes Must Agree on a Global Order

Consider two independent writes:

```text
P1: W(X, 100)

P2: W(X, 200)
```

Suppose two other processes observe:

```text
P3:
    R(X) -> 100
    R(X) -> 200

P4:
    R(X) -> 200
    R(X) -> 100
```

P3's observations imply:

```text
W(X, 100) -> W(X, 200)
```

P4's observations imply:

```text
W(X, 200) -> W(X, 100)
```

Assuming these are the only writes, no single sequential history can satisfy both observations.

Therefore, this execution violates sequential consistency.

Processes may observe different prefixes of a global history or skip intermediate versions, but their observations must not contradict the common ordering.

## 7. Composability of Sequential Consistency

Unlike linearizability, sequential consistency is not composable in general.

Even if individual objects are sequentially consistent, their combined execution may not satisfy sequential consistency.

Consider X = 0 and Y = 0 initially.

```text
Process P1:
    W(X, 1)
    R(Y) -> 0

Process P2:
    W(Y, 1)
    R(X) -> 0
```

From program order:

```text
W(X, 1) -> R(Y)
W(Y, 1) -> R(X)
```

From the observed read values:

```text
R(Y) -> W(Y, 1)
R(X) -> W(X, 1)
```

Combining these relationships produces a cycle:

```text
W(X, 1)
    |
    v
R(Y) -> 0
    |
    v
W(Y, 1)
    |
    v
R(X) -> 0
    |
    v
W(X, 1)
```

No valid global sequential ordering can satisfy this cycle.

Although X and Y may individually satisfy sequential consistency, their combined history does not.

This makes independently implementing sequential consistency across partitions more challenging.

## 8. Implementing Sequential Consistency

Sequential consistency can be implemented using mechanisms such as:

- Centralized operation sequencing.
- Total-order broadcast.
- Ordered replication logs.
- Synchronization mechanisms that preserve program order.
- Session tracking to prevent incompatible observations.

For example, replicas may receive updates in a common global order but apply them at different times.

```text
Global write order:

W(X, 10) -> W(X, 20) -> W(X, 30)

Replica R1: Applied all three writes.
Replica R2: Applied the first two writes.
Replica R3: Applied only the first write.
```

Different replicas may temporarily contain different versions.

However, applying writes in the same order alone is insufficient to guarantee sequential consistency.

The system must also ensure that reads and subsequent writes preserve each process's program order and remain compatible with the global history.

## 9. Cost and Trade-offs

Sequential consistency relaxes the real-time ordering requirement of linearizability.

This can allow implementations to use buffering, delayed propagation and asynchronous replication without immediately exposing every completed write to every process.

### Advantages

- More flexibility in operation scheduling.
- Potentially lower synchronization overhead.
- Allows delayed visibility of updates across processes.
- Provides a common logical ordering of operations.

### Limitations

- Reads may return stale data.
- Still requires mechanisms to maintain a common global ordering.
- Not composable in general.
- Unsuitable for operations that strictly require the latest completed state.

Sequential consistency does not automatically guarantee higher availability or lower latency. These properties depend on the implementation.

## 10. Linearizability vs. Sequential Consistency

| Property | Linearizability | Sequential Consistency |
|----------|-----------------|------------------------|
| Global sequential order | Required | Required |
| Program order | Preserved | Preserved |
| Real-time order | Preserved | Not required |
| Stale reads after completed writes | Not permitted | May be permitted |
| Concurrent operations | Allowed | Allowed |
| Composability | Yes | No, in general |
| Coordination requirements | Generally stronger | Potentially lower |
| Consistency strength | Stronger | Weaker |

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

Every linearizable history is sequentially consistent, but every sequentially consistent history is not necessarily linearizable.

## 11. Key Takeaways

- Sequential consistency requires a single valid global sequential history.
- Each individual process's program order must be preserved.
- Real-time ordering across different processes is not mandatory.
- Stale reads are permitted only when they remain consistent with the global history.
- Different processes cannot observe conflicting global operation orders.
- Sequential consistency is not composable in general.
- The fundamental difference between linearizability and sequential consistency is the preservation of real-time ordering.