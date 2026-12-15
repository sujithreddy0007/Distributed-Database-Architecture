# Linearizability

## 1. Introduction

Linearizability is a strong consistency model that guarantees that every operation appears to execute atomically at some instant between its invocation and completion, while preserving real-time ordering.

Even though multiple processes interact with different replicas concurrently, the system behaves as though there were a single logical copy of the data.

### Fundamental Properties

- Operations appear to execute atomically.
- All operations fit into a valid sequential history.
- Real-time ordering of non-overlapping operations is preserved.
- Reads observe the latest write in the linearized history.

## 2. Real-Time Ordering

If operation A completes before operation B begins, A must precede B in the linearized history.

Consider X = 0 initially.

```text
Time -------------------------------------->

P1: [ Write(X, 100) ]

P2:                       [ Read(X) ]
```

Since the write completes before the read begins:

- Read(X) = 100 is valid.
- Read(X) = 0 is invalid.

This guarantee applies even when the processes communicate with different replicas.

## 3. Linearization Point

A linearization point is the conceptual instant at which an operation appears to take effect atomically.

```text
Invocation                         Response
    |                                  |
    |---------------*------------------|
                    |
             Linearization Point
```

Internally, an operation may involve multiple steps, such as network communication, replication and disk writes. However, its external behaviour must appear atomic.

The exact linearization point depends on the implementation.

## 4. Concurrent Operations

Linearizability does not prevent concurrent execution.

Consider two overlapping write operations:

```text
Time -------------------------------------->

P1: [ Write(X, 100)          ]

P2:        [ Write(X, 200)          ]
```

Since these operations overlap, either ordering may be valid:

```text
W(X, 100) -> W(X, 200)
Final value: 200

OR

W(X, 200) -> W(X, 100)
Final value: 100
```

However, all subsequent observations must remain consistent with the chosen ordering.

Therefore, linearizability requires logical sequential ordering, not necessarily physical sequential execution.

## 5. Linearizability in Replicated Systems

Consider three replicas:

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

Suppose the write of X = 200 has completed successfully.

A subsequent read from R2 must not return X = 100, even though R2 contains stale data.

The system must obtain the latest value, wait until it can safely serve the read, or reject the request.

Similarly, the following consecutive reads violate linearizability if no intervening write occurs:

```text
Read(X) from R1 -> 200
Read(X) from R2 -> 100
```

Linearizability therefore guarantees monotonic reads, but monotonic reads alone do not guarantee linearizability.

## 6. Implementing Linearizability

Linearizability is a consistency guarantee rather than a specific implementation mechanism.

### Shared-Memory Systems

Common mechanisms include:

- Mutexes and locks.
- Atomic instructions.
- Compare-and-Swap (CAS).
- Memory barriers.

Compare-and-Swap atomically updates a value only if its current value matches the expected value.

```text
Initially: X = 100

Thread A: CAS(X, 100, 200)
Thread B: CAS(X, 100, 300)

Thread A succeeds.
Thread B fails because X is now 200.
```

A successful CAS operation can serve as a linearization point.

### Distributed Systems

Distributed systems commonly use:

- Consensus algorithms such as Raft and Multi-Paxos.
- Leader-based replication.
- Quorum-based atomic register protocols.
- Leadership verification and fencing.

A typical consensus-based write flow:

```text
Client Request
      |
      v
    Leader
      |
      v
Replicate Operation
      |
      v
Establish Commitment
      |
      v
Apply Operation
      |
      v
Client Acknowledgement
```

Consensus establishes agreement on operation ordering. However, correct read handling, leadership verification and failure recovery are also necessary to guarantee linearizability.

## 7. Cost of Linearizability

Linearizability introduces additional synchronization and coordination overhead.

### In Shared-Memory Systems

- Atomic instruction overhead.
- Cache coherence traffic.
- Memory ordering constraints.
- Lock contention.
- Retrying failed atomic operations.

### In Distributed Systems

- Network communication.
- Waiting for replica acknowledgements.
- Consensus coordination.
- Leader election and failure recovery.

These requirements can increase latency, reduce throughput under contention and affect availability during network partitions.

## 8. Composability of Linearizability

Linearizability is composable, meaning that if individual objects are linearizable, their combined history of individual operations is also linearizable.

```text
Object X -> Linearizable
Object Y -> Linearizable
Object Z -> Linearizable

Combined History -> Linearizable
```

This property allows distributed systems to implement linearizability independently across objects or partitions.

However, composability does not guarantee multi-object transaction atomicity.

Consider a bank transfer:

```text
Account A = 1000
Account B = 500

1. Deduct 200 from Account A.
2. Add 200 to Account B.
```

Even if both operations are individually linearizable, another process may observe the intermediate state:

```text
Account A = 800
Account B = 500
```

Additional transaction mechanisms are required to make the entire transfer atomic.

## 9. Linearizability and CAP Theorem

Consistency in the CAP theorem refers to linearizability.

During a network partition, a replica may be unable to determine whether another replica has accepted a newer write.

Returning stale data may violate linearizability. Therefore, the system may need to reject or delay requests, sacrificing availability to preserve consistency.

## 10. Linearizability and Quorums

The standard quorum intersection condition is:

```text
W + R > N
```

Where:

- N = Total number of replicas.
- W = Write quorum.
- R = Read quorum.

Although this condition guarantees quorum intersection for a fixed replica set, it does not independently guarantee linearizability.

Incomplete writes, concurrent updates and witness-only intersections can still introduce consistency problems.

Additional mechanisms, such as blocking read repair and correct version ordering, are required in quorum-based atomic register protocols.

## 11. Practical Applications

- Distributed locking.
- Leader election and coordination.
- Atomic inventory reservations.
- Distributed counters.
- Configuration management.
- Conditional updates using Compare-and-Swap.

## 12. Key Takeaways

- Linearizability preserves both program order and real-time order.
- Every operation appears to take effect at a single atomic instant.
- Concurrent operations are allowed if their observable behaviour forms a valid sequential history.
- Linearizability is composable but does not automatically provide multi-object transaction atomicity.
- Quorum intersection alone does not guarantee linearizability.
- Strong consistency guarantees come at the cost of synchronization, coordination and potentially reduced availability.