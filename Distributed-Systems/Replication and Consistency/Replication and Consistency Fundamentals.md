# Replication and Consistency Fundamentals

## 1. Replication

Replication is the process of maintaining copies of the same data across multiple nodes in a distributed system.

Each node that maintains a copy of the data is called a **replica**.

### Objectives of Replication

- **High availability:** Keep data accessible even when some nodes fail.
- **Fault tolerance:** Allow the system to withstand node failures.
- **Durability:** Reduce the risk of permanent data loss.
- **Read scalability:** Distribute read requests across multiple replicas.
- **Reduced latency:** Place replicas geographically closer to users.

### Replication Architectures

| Architecture | Functionality |
|---|---|
| Single-leader replication | One leader accepts writes and propagates them to followers. |
| Multi-leader replication | Multiple leaders accept writes and synchronize their changes. |
| Leaderless replication | Clients or coordinators perform operations against multiple replicas without a designated leader. |

Replication introduces additional challenges, including replication lag, conflicting writes, replica divergence and consistency management.

---

## 2. Replica Divergence

Replica divergence occurs when different replicas maintain different versions of the same data.

Consider three replicas initially storing `X = **100**`.

A write operation updates X to **200**, but the update has not yet reached every replica.

| Replica | Value | Version |
|---|---:|---|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

The replicas are temporarily inconsistent.

### Causes of Replica Divergence

- Asynchronous replication.
- Network delays and partitions.
- Node failures.
- Incomplete write operations.
- Concurrent writes to different replicas.
- Out-of-order message delivery.

Replica divergence can occur in two major forms:

- **Replication lag:** Some replicas have not yet received newer updates.
- **Conflicting histories:** Different replicas independently accept writes that do not causally depend on each other.

Replication lag can often be resolved by propagating missing updates, whereas conflicting histories may require explicit conflict resolution.

---

## 3. Consistency in Distributed Systems

Consistency defines the guarantees a distributed system provides regarding the visibility, ordering and results of operations performed by multiple processes.

Consider a client performing:

``` Write(X, **200**) Read(X) ```

Depending on the consistency model and execution history, the read may be guaranteed to return **200** or may be permitted to return an older version.

Consistency models formally define which observations and execution histories are considered valid.

### Database Consistency vs. Distributed Consistency

| ACID Consistency | Distributed Consistency |
|---|---|
| Concerns database invariants and correctness constraints. | Concerns operation ordering and visibility across processes and replicas. |
| Ensures transactions preserve valid database states. | Defines what values clients are allowed to observe. |
| Example: Account balance must not become negative. | Example: A read must observe a previously completed write. |

These are related but fundamentally different concepts.

---

## 4. CAP Theorem

The **CAP** theorem states that during a network partition, a distributed data system cannot simultaneously guarantee both linearizable consistency and availability.

### CAP Properties

**Consistency (C)**

Every operation behaves as though it were executed against a single, up-to-date logical copy of the data. In the formal **CAP** theorem, consistency refers to linearizability.

**Availability (A)**

Every request received by a non-failing node eventually receives a valid response, without requiring the request to wait indefinitely for unavailable nodes.

**Partition Tolerance (P)**

The system continues operating according to its guarantees despite communication failures between groups of nodes.

### Understanding CAP with an Example

Consider two replicas:

``` Replica A: X = **100** Replica B: X = **100** ```

A network partition prevents communication between A and B.

A client updates X to **200** on Replica A.

``` Replica A: X = **200**

     Network Partition

Replica B: X = **100** ```

Another client sends a read request to Replica B.

The system has two choices:

- Return **100**, maintaining availability but potentially violating linearizability.
- Reject or block the operation, preserving consistency but sacrificing availability.

### CAP Classifications

| Configuration | Behaviour during a network partition |
|---|---|
| CP | Preserves consistency but may reject or block operations. |
| AP | Preserves availability but may permit inconsistent observations. |
| CA | Can provide consistency and availability when partitions are excluded. |

### Important Observations

- **CAP** does not simply mean choosing any two of three properties at all times.
- The consistency-availability trade-off becomes unavoidable during a network partition.
- In practical distributed systems, network partitions cannot be completely eliminated.
- **CAP** availability is a formal guarantee, not simply a percentage of system uptime.
- A database may provide different consistency and availability guarantees for different operations.

---

## 5. Consistency Models

A consistency model is a formal contract between a distributed system and its clients that defines the permitted ordering and visibility of operations.

It determines:

- When a write becomes visible to other processes.
- Whether reads can return older versions.
- Whether processes must observe operations in the same order.
- Whether real-time ordering must be preserved.
- How causally related operations must be observed.

### Major Consistency Models

| Model | Fundamental Guarantee |
|---|---|
| Linearizability | Operations appear atomic and respect real-time ordering. |
| Sequential Consistency | Operations appear in a common sequential order that preserves each process's program order. |
| Causal Consistency | Causally related operations are observed in causal order. |
| Eventual Consistency | Replicas eventually converge when updates stop and synchronization succeeds. |

Under standard read/write consistency definitions:

```
Linearizability
       ↓
### Sequential Consistency
       ↓
### Causal Consistency
```

Each model in this hierarchy provides stronger guarantees than the model below it.

Eventual consistency primarily describes convergence rather than operation ordering, so it is not necessarily another step in this hierarchy without additional assumptions.

---

## 6. Strong vs. Weak Consistency

### Strong Consistency

Strong consistency generally refers to consistency guarantees that prevent clients from observing outdated or incompatible states according to a specified model.

Linearizability is a common example of strong consistency.

Consider:

``` P1: Write(X, **200**) → Completed

P2: Read(X) → **200** ```

If the read begins after the write completes, linearizability requires it to return **200** or a newer version.

### Weak Consistency

Weak consistency permits certain observations that stronger consistency models prohibit, such as temporarily stale reads or different observation orders for concurrent operations.

``` P1: Write(X, **200**) → Completed

P2: Read(X) → **100** ```

Such a result may be permitted under weaker consistency guarantees.

### Comparison

| Strong Consistency | Weak Consistency |
|---|---|
| Stronger visibility and ordering guarantees. | More relaxed visibility or ordering guarantees. |
| Often requires additional coordination. | Can reduce coordination requirements. |
| May increase operation latency. | Can provide lower operation latency. |
| May sacrifice availability during partitions. | Can enable higher availability during partitions. |
| Simplifies certain application correctness requirements. | May require application-level conflict handling. |

Strong and weak consistency are broad classifications rather than individual formal consistency models.

---

## 7. Total Order

A total order establishes an ordering relationship between every pair of operations.

Consider four operations:

``` A → B → C → D ```

Every operation has a defined position relative to every other operation.

For any two distinct operations, one must precede the other.

### Example

Two processes perform operations:

``` P1: W(X, 10), W(X, 20)

P2: W(Y, 30), W(Y, 40) ```

One possible total order is:

```
W(X, 10)
    ↓
W(Y, 30)
    ↓
W(X, 20)
    ↓
W(Y, 40)
```

All operations have a position in a common sequential history.

Linearizability and sequential consistency require histories that can be represented using a valid total order, although they impose different ordering constraints.

---

## 8. Partial Order

A partial order establishes ordering relationships only between events that are required to be ordered.

Independent events do not necessarily have a defined ordering relationship.

Consider:

```
    A
    / \
    B   C
    \ /
    D
```

The relationships are:

- A precedes B.
- A precedes C.
- B precedes D.
- C precedes D.
- B and C are not ordered relative to each other.

B and C are considered concurrent in this ordering.

Causal consistency uses partial ordering to preserve causal dependencies without requiring all independent events to be globally ordered.

### Total Order vs. Partial Order

| Total Order | Partial Order |
|---|---|
| Every pair of events is comparable. | Some pairs of events may be incomparable. |
| Establishes a common sequence. | Establishes dependency relationships. |
| Orders independent operations as well. | Allows independent operations to remain unordered. |
| Used in linearizable and sequential histories. | Used to represent causal histories. |

---

## 9. Real-Time Order

Real-time order describes the ordering of operations based on their invocation and completion in actual execution.

If operation A completes before operation B begins, A must precede B in a history that respects real-time order.

``` Time ──────────────────────────────>

P1: [ Write(X, **100**) ]

P2:                     [ Read(X) ] ```

The write completes before the read begins.

Therefore, under linearizability, the read must observe that write or a newer write.

### Overlapping Operations

``` Time ──────────────────────────────>

P1: [ Write(X, **100**)       ]

P2:          [ Write(X, **200**)       ] ```

These operations overlap.

Real-time ordering alone does not require one particular order between them. Either ordering may be valid, provided the resulting history satisfies the object's semantics and other constraints.

Linearizability preserves real-time order without requiring globally synchronized physical clocks.

---

## 10. Program Order

Program order is the order in which operations are issued by an individual sequential process.

Consider:

```
Process P1:
    W(X, 10)
    W(Y, 20)
    R(Z)
```

The program order is:

``` W(X, 10) → W(Y, 20) → R(Z) ```

Similarly:

```
Process P2:
    R(X)
    W(Z, 30)
```

The program order is:

``` R(X) → W(Z, 30) ```

Program order defines ordering constraints within each process. It does not independently establish a global order between operations belonging to different processes.

Sequential consistency preserves each process's program order while allowing different valid interleavings of operations across processes.

### Real-Time Order vs. Program Order

| Real-Time Order | Program Order |
|---|---|
| Concerns invocation and completion times. | Concerns the operation sequence within a process. |
| Can establish ordering across different processes. | Establishes ordering within an individual process. |
| Required by linearizability. | Required by linearizability, sequential consistency and causal consistency under standard definitions. |

---

## 11. Happens-Before Relationship

The happens-before relationship, introduced by Leslie Lamport, establishes causal ordering between events in distributed systems.

It is represented using:

``` A → B ```

This means event A causally precedes event B.

The happens-before relationship is established through three fundamental rules.

### Rule 1: Local Process Ordering

If two events occur within the same sequential process, the earlier event happens before the later event.

``` P1: A → B → C ```

Therefore:

``` A → B B → C ```

### Rule 2: Message Communication

Sending a message happens before receiving that message.

```
P1: Send(M)
    |
    | Message
    v
P2: Receive(M)
```

Therefore:

``` Send(M) → Receive(M) ```

Communication establishes causal relationships between different processes.

### Rule 3: Transitivity

If A happens before B and B happens before C, then A happens before C.

``` A → B B → C

Therefore:

A → C ```

### Concurrent Events

Two events are considered concurrent if neither happens before the other.

``` P1: Write(X, **100**)

P2: Write(Y, **200**) ```

If neither process has observed or communicated information about the other's operation, the operations may be causally concurrent.

Concurrent events do not necessarily execute simultaneously in physical time. They are concurrent because no causal ordering relationship has been established between them.

### Practical Database Example

```
P1: Write(Post, *New Announcement*)
    |
    v
P2: Read(Post)
    Write(Comment, *Great announcement!*)
```

The comment causally depends on the creation of the post.

A causally consistent system tracking these dependencies must not expose the comment without making its causal predecessor available.

Logical clocks and vector clocks help distributed systems represent and track such relationships without relying on synchronized physical clocks.

---

## 12. Summary

| Concept | Purpose |
|---|---|
| Replication | Maintains multiple copies of data. |
| Replica Divergence | Describes differences between replica states or histories. |
| Consistency | Defines valid operation ordering and visibility. |
| CAP Theorem | Explains the consistency-availability trade-off during partitions. |
| Consistency Models | Define formal guarantees provided to clients. |
| Total Order | Establishes an ordering between every pair of events. |
| Partial Order | Establishes ordering between dependent events. |
| Real-Time Order | Preserves ordering based on operation invocation and completion. |
| Program Order | Preserves the sequence of operations within a process. |
| Happens-Before | Establishes causal relationships between distributed events. |

Replication improves availability, durability and scalability, but introduces challenges involving data synchronization, operation ordering and replica divergence. Consistency models define how distributed systems manage these challenges and what guarantees they provide to applications.