# Quorum-Based Replication

## 1. Read and Write Quorums

Quorum-based replication is a mechanism in which read and write operations require responses from a specified number of replicas rather than necessarily communicating successfully with every replica.

The objective is to balance consistency, availability, fault tolerance and coordination overhead.

### Quorum Parameters

- N: Total number of replicas responsible for a data item.
- W: Minimum number of replica acknowledgements required for a successful write.
- R: Minimum number of replica responses required for a successful read.

Consider a system with:

```text
N = 5
W = 3
R = 3
```

### Write Operation

A client performs Write(X, 200).

```text
Coordinator
     |
     +----> R1: X = 200 (ACK)
     +----> R2: X = 200 (ACK)
     +----> R3: X = 200 (ACK)
     +----> R4: Pending
     +----> R5: Pending
```

Once three required acknowledgements are received, the coordinator can acknowledge the write as successful.

The remaining replicas may receive the update asynchronously.

### Read Operation

A subsequent read receives responses from three replicas.

| Replica | Value | Version |
|---------|-------|---------|
| R3 | 200 | V2 |
| R4 | 100 | V1 |
| R5 | 100 | V1 |

The coordinator compares the versions and identifies V2 as the newer version.

```text
Read(X) -> 200
```

The coordinator does not necessarily select the value returned by the majority of responding replicas. It selects the appropriate version according to the protocol's version ordering and conflict resolution rules.

---

## 2. Quorum Intersection

Quorum intersection ensures that every read quorum overlaps with every write quorum.

The standard condition is:

```text
W + R > N
```

For a fixed replica set, the minimum number of overlapping replicas is:

```text
Minimum Intersection = max(0, W + R - N)
```

### Example

```text
N = 5
W = 3
R = 3

W + R = 6 > 5
```

Consider the following quorums:

```text
Write Quorum = {R1, R2, R3}

Read Quorum  = {R3, R4, R5}

Intersection = {R3}
```

At least one replica participating in the read has participated in the successful write.

This allows the read to discover the acknowledged write or a version that supersedes it, assuming appropriate version management.

### When Quorums Do Not Intersect

```text
N = 5
W = 2
R = 2

W + R = 4 < 5
```

Possible quorums:

```text
Write Quorum = {R1, R2}

Read Quorum  = {R4, R5}

Intersection = {}
```

The read may not encounter any replica containing the latest acknowledged write.

### Write-Write Intersection

To guarantee that any two write quorums intersect:

```text
2W > N
```

However, write-write intersection alone does not serialize concurrent writes or prevent conflicts. Additional coordination or version management is required.

### Important Limitation

Quorum intersection alone does not guarantee linearizability.

Consistency problems can still arise because of:

- Incomplete writes.
- Concurrent writes.
- Incorrect version ordering.
- Sloppy quorums.
- Witness-only quorum intersections.
- Incorrect failure recovery.

---

## 3. Majority Quorums

A majority quorum requires participation from more than half of the replicas.

The majority quorum size is:

```text
Q = floor(N / 2) + 1
```

When both read and write quorums use a majority:

```text
R = W = Q
```

The quorum intersection condition is automatically satisfied.

### Examples

| Total Replicas (N) | Majority Quorum (Q) | Maximum Unavailable Replicas |
|--------------------|---------------------|------------------------------|
| 3 | 2 | 1 |
| 4 | 3 | 1 |
| 5 | 3 | 2 |
| 6 | 4 | 2 |
| 7 | 4 | 3 |
| 11 | 6 | 5 |

The maximum number of unavailable replicas while still being able to form a majority is:

```text
Maximum Failures = N - Q

                 = floor((N - 1) / 2)
```

Odd replica counts are often preferred because adding one replica to an odd-sized majority group does not increase its majority failure tolerance.

For example, both five-node and six-node groups can tolerate two unavailable nodes while maintaining a majority.

---

## 4. Quorum-Based Fault Tolerance

To tolerate f unavailable nodes while maintaining a majority quorum, the minimum number of participants required is:

```text
N = 2f + 1
```

The corresponding majority quorum is:

```text
Q = f + 1
```

### Example: Tolerating Five Node Failures

```text
f = 5

N = 2(5) + 1
N = 11

Q = floor(11 / 2) + 1
Q = 6
```

If five nodes fail:

```text
Available Nodes = 11 - 5 = 6

Quorum Achieved
```

If six nodes fail:

```text
Available Nodes = 11 - 6 = 5

Quorum Not Achieved
```

Therefore, an eleven-node majority group can tolerate a maximum of five unavailable nodes while maintaining a majority.

### Network Partition Example

Suppose seven replicas are divided into two groups because of a network partition.

```text
N = 7
Q = 4

Partition A: {R1, R2, R3, R4}

          Network Partition

Partition B: {R5, R6, R7}
```

Partition A can form a majority quorum.

Partition B cannot form a majority quorum.

A correctly implemented majority-based protocol can prevent both partitions from independently establishing conflicting authoritative decisions.

### General Read and Write Failure Tolerance

For arbitrary read and write quorum sizes:

```text
Read Failure Tolerance  = N - R

Write Failure Tolerance = N - W
```

For both operations to remain available:

```text
Failure Tolerance = N - max(R, W)
```

These formulas describe quorum availability under fixed membership and crash/unavailability assumptions. They do not independently guarantee data durability or consistency.

---

## 5. Incomplete Writes

An incomplete write occurs when an update reaches some replicas but fails to obtain the required write quorum.

This can happen because of:

- Network failures.
- Coordinator failures.
- Replica failures.
- Request timeouts.

### Example

Consider:

```text
N = 3
W = 2
R = 2
```

Initially:

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 100 | V1 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

A client attempts to update X to 200.

The update reaches R1, but the coordinator fails before obtaining the required write quorum.

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |

```text
Required acknowledgements = 2
Received acknowledgements = 1

Write quorum not achieved.
```

The write is incomplete, but its effects may remain visible on R1.

A client timeout does not necessarily mean that the operation had no effect. Its final outcome may be uncertain.

---

## 6. Monotonicity of Quorum Reads

Monotonic reads guarantee that once a client observes a particular version, subsequent reads do not return causally older versions of that data.

Quorum reads do not automatically provide this guarantee.

Consider the previous incomplete write scenario:

```text
R1: X = 200, Version = V2
R2: X = 100, Version = V1
R3: X = 100, Version = V1

N = 3
W = 2
R = 2
```

### First Read

```text
Read Quorum = {R1, R2}

R1 returns V2: X = 200
R2 returns V1: X = 100

Coordinator returns X = 200.
```

### Second Read

```text
Read Quorum = {R2, R3}

R2 returns V1: X = 100
R3 returns V1: X = 100

Coordinator returns X = 100.
```

The client observes:

```text
First Read  -> 200
Second Read -> 100
```

This violates monotonic reads because the client moves backward to an older version.

It also violates linearizability under the assumed read/write register semantics.

### Why Quorum Intersection Does Not Prevent This

```text
W + R = 4 > 3
```

The quorum intersection condition is satisfied.

However, the write of V2 never achieved its required write quorum.

Therefore, there is no guarantee that every subsequent read quorum intersects a replica containing V2.

Once a read exposes V2, additional mechanisms are needed to prevent subsequent reads from returning V1.

Blocking read repair is one such mechanism.

---

## 7. Read Repair

Read repair is a replica synchronization mechanism that detects and repairs inconsistent replica states during read operations.

When a coordinator receives different versions from replicas, it identifies the appropriate version and propagates it to stale replicas.

### Example

```text
R1: X = 200, Version = V2
R2: X = 100, Version = V1
R3: X = 100, Version = V1
```

A read receives responses from R1 and R2.

```text
Coordinator
     |
     +----> R1 returns V2
     |
     +----> R2 returns V1
     |
     v
Compare Versions
     |
     v
Identify V2 as Newer
     |
     v
Repair Stale Replica R2
```

There are two common approaches to read repair.

### 7.1 Blocking Read Repair

In blocking read repair, the coordinator waits until the selected version has been propagated to a sufficient number of replicas before returning the read result.

Consider:

```text
N = 3
W = 2
R = 2
```

Initial state:

```text
R1: V2
R2: V1
R3: V1
```

Read operation:

```text
1. Read from R1 and R2.
2. Identify V2 as the newer version.
3. Propagate V2 to R2.
4. Wait for the required repair acknowledgement.
5. Return V2 to the client.
```

After repair:

```text
R1: V2
R2: V2
R3: V1
```

Now every possible read quorum intersects at least one replica containing V2 or a subsequent version.

```text
{R1, R2} -> V2
{R1, R3} -> V2
{R2, R3} -> V2
```

This prevents the monotonicity violation demonstrated earlier, assuming fixed membership, correct version ordering and no rollback of acknowledged replica state.

### Advantages

- Prevents subsequent quorum reads from missing the repaired version.
- Supports monotonic quorum reads.
- Reduces inconsistencies before completing the read.

### Limitations

- Increases read latency.
- Introduces additional network communication.
- May prevent a read from completing if the required repair quorum is unavailable.

### 7.2 Non-Blocking Read Repair

In non-blocking read repair, the coordinator returns the selected value immediately and performs replica repair asynchronously.

```text
1. Read from R1 and R2.
2. Identify V2 as the newer version.
3. Return V2 to the client.
4. Schedule asynchronous repair of R2.
```

Before the repair completes, another read may access R2 and R3.

```text
First Read  -> V2
Second Read -> V1
```

Therefore, non-blocking read repair alone does not guarantee monotonic quorum reads.

### Blocking vs. Non-Blocking Read Repair

| Property | Blocking Read Repair | Non-Blocking Read Repair |
|----------|----------------------|--------------------------|
| Repair execution | Before returning the response | Asynchronously |
| Read latency | Potentially higher | Generally lower |
| Monotonic quorum reads | Can guarantee with appropriate protocol | Not guaranteed by repair alone |
| Replica synchronization | Immediate for required repair targets | Eventual |
| Availability | May be reduced by repair requirements | Fewer immediate repair requirements |

Read repair primarily repairs inconsistencies discovered during reads. Data that is rarely accessed may require background anti-entropy mechanisms for synchronization.

---

## 8. Witness Replicas

A witness replica is a lightweight replication participant that contributes to coordination or quorum formation without necessarily maintaining a complete materialized copy of the dataset.

Depending on the replication protocol, a witness may maintain:

- Voting information.
- Leadership and election metadata.
- Version information.
- Commit metadata.
- Replication logs or recoverable operation records.

Some witnesses store only metadata, while others retain actual write operations in a log.

Witness replicas can reduce full-dataset storage overhead while increasing the number of participants available for coordination.

However, witness replicas must not automatically be treated as equivalent to full data replicas.

### Storage Example

Consider a dataset of 1 TB.

```text
Configuration A:

11 full replicas
Full-dataset storage = 11 TB
```

```text
Configuration B:

6 full replicas
5 witness replicas
Full-dataset storage = 6 TB
```

The second configuration reduces full-dataset storage by 5 TB, excluding witness metadata, replication logs and other storage overhead.

This is an illustrative configuration rather than a universally supported database architecture.

---

## 9. Voting Quorum vs. Data Quorum

Witness-based replication introduces an important distinction between coordination availability and data availability.

### Voting Quorum

A voting quorum determines whether enough participants are available to make a coordination decision.

It may be used for:

- Leader election.
- Leadership verification.
- Consensus participation.
- Establishing authoritative decisions.

### Data Quorum

A data quorum determines whether enough data-bearing replicas are available to store, retrieve or validate the required data versions.

It is concerned with:

- Data durability.
- Data availability.
- Version visibility.
- Data-bearing quorum intersection.

| Voting Quorum | Data Quorum |
|---------------|-------------|
| Establishes coordination decisions. | Establishes data access and storage requirements. |
| May include metadata-only witnesses. | Requires appropriate data-bearing participants. |
| Counts eligible voters. | Counts replicas capable of providing required data. |
| Does not independently guarantee data availability. | Helps establish data availability and durability. |

---

## 10. Data-Bearing Quorum Intersection

Consider the following witness-based architecture:

```text
Total Participants = 11

Full Data Replicas = 6
Witness Replicas   = 5

Majority Quorum    = 6

W = 6
R = 6
```

Assume the witnesses store only version metadata, not actual values or recoverable write logs.

### Initial State

| Replica | Value | Version |
|---------|-------|---------|
| R1 | 200 | V2 |
| R2 | 100 | V1 |
| R3 | 100 | V1 |
| R4 | 100 | V1 |
| R5 | 100 | V1 |
| R6 | 100 | V1 |
| W1-W5 | No actual value | V2 metadata |

Suppose a naive replication protocol acknowledges the write using:

```text
Write Quorum = {R1, W1, W2, W3, W4, W5}
```

Although six participants acknowledged the operation, only one full replica contains the latest value.

### Failure Scenario

Suppose five full replicas fail, including R1.

```text
Failed:

R1, R2, R3, R4, R5

Available:

R6, W1, W2, W3, W4, W5
```

The remaining full replica contains stale data.

```text
R6: X = 100, Version = V1

Witnesses: Version = V2
           Actual Value = Unavailable
```

The system can still form a majority voting quorum:

```text
Available Participants = 1 + 5 = 6

Voting Quorum Achieved
```

However, the latest value is inaccessible.

### Does W + R > N Solve This Problem?

```text
W + R = 6 + 6 = 12 > 11
```

The standard quorum intersection condition is satisfied.

Consider:

```text
Write Quorum = {R1, W1, W2, W3, W4, W5}

Read Quorum  = {R6, W1, W2, W3, W4, W5}

Intersection = {W1, W2, W3, W4, W5}
```

There are five overlapping participants, but none contains the actual value.

```text
Participant Intersection  = 5

Data-Bearing Intersection = 0
```

Therefore, ordinary quorum intersection does not guarantee data-bearing quorum intersection when metadata-only witnesses are included.

If the witnesses know that V2 exists, the system can detect that R6 is stale.

To preserve linearizability, the system must reject or delay the read rather than return V1 as the current value.

Consistency can be preserved by sacrificing availability.

---

## 11. Establishing Safe Data Quorums

One approach is to maintain separate requirements for voting and data replication.

Consider:

```text
Total Participants = 11
Full Data Replicas = 6
Witness Replicas   = 5

Voting Quorum      = 6

Data Write Quorum  = 4
Data Read Quorum   = 3
```

The data-bearing quorum condition becomes:

```text
W_data + R_data > N_data

4 + 3 > 6
```

Every successful data read quorum must intersect every successful data write quorum in at least one full data replica.

A successful write must be durably stored on at least four full replicas, in addition to satisfying the protocol's coordination requirements.

If only one full replica remains available:

```text
Available Data Replicas = 1

Required Data Read Quorum = 3

Read Cannot Complete
```

The system sacrifices availability rather than serving potentially inconsistent data.

### Generalized Intersection Condition

If metadata-only witnesses are counted in the same quorum calculation, let:

```text
N = Total Participants
K = Number of Metadata-Only Witnesses
W = Write Quorum
R = Read Quorum
```

To guarantee that the intersection contains at least one data-bearing replica, the minimum intersection must exceed the total number of witnesses.

```text
W + R - N > K
```

Rearranging:

```text
W + R > N + K
```

For the eleven-node example:

```text
N = 11
K = 5

W + R > 16
```

One possible configuration is:

```text
W = 9
R = 8

Minimum Intersection = 9 + 8 - 11
                     = 6
```

Since there are only five witnesses, at least one overlapping participant must be a full replica.

This is a sufficient mathematical condition for data-bearing intersection when quorums are otherwise unrestricted. It is not a complete consistency protocol.

The disadvantage is that larger quorum requirements significantly reduce availability.

Separate data quorum requirements or protocol-specific quorum rules can provide more practical alternatives.

---

## 12. Witness Replicas and Failure Recovery

When a full replica fails, its stored records are not automatically transferred to a witness.

The remaining full replicas normally retain their own copies of the replicated data.

For permanent replica failures, a typical recovery process is:

```text
Detect Replica Failure
          |
          v
Provision Replacement Replica
          |
          v
Transfer Snapshot from Healthy Replica
          |
          v
Replay Subsequent Replication Logs
          |
          v
Catch Up with Current State
          |
          v
Safely Join Replica Group
```

A witness may be promoted to a full replica if the replication protocol supports this operation.

However, promotion requires:

- Sufficient storage capacity.
- Access to a valid data snapshot or recoverable history.
- Synchronization of missing updates.
- Safe membership and role transitions.

### Metadata-Only vs. Log-Bearing Witnesses

| Metadata-Only Witness | Log-Bearing Witness |
|-----------------------|---------------------|
| Stores coordination or version metadata. | May retain actual replicated operations. |
| Cannot reconstruct missing values from metadata alone. | May support recovery through retained logs and an appropriate base state. |
| Lower storage requirements. | Additional log storage requirements. |
| Primarily supports coordination. | May contribute to both coordination and recovery. |

If the only replica containing an acknowledged value is permanently lost, metadata-only witnesses cannot reconstruct that value.

Recovery is possible only if the required data or equivalent recoverable information exists elsewhere.

---

## 13. Availability, Consistency and Durability Trade-offs

Witness replicas demonstrate that voting availability, data availability and data durability are separate properties.

### Quorum Availability

Can enough eligible participants respond to establish a quorum?

### Data Availability

Can the system access the required data or reconstruct its current state?

### Data Consistency

Can the system return a result that satisfies its promised consistency model?

### Data Durability

Can acknowledged data survive failures without being permanently lost?

### Comparison

| Property | 11 Full Replicas | 6 Full Replicas + 5 Metadata-Only Witnesses |
|----------|------------------|---------------------------------------------|
| Voting participants | 11 | 11 |
| Majority voting quorum | 6 | 6 |
| Voting failure tolerance | 5 | 5 |
| Full data copies when synchronized | 11 | 6 |
| Full-dataset storage overhead | Higher | Lower |
| Data-bearing quorum intersection with W = R = 6 | Guaranteed | Not guaranteed |
| Data availability after five failures | Majority data quorum remains possible | Depends on which replicas fail |
| Data durability | Depends on write acknowledgement and persistence rules | Depends on data-bearing acknowledgement and recovery rules |

Witness replicas can improve coordination availability without providing equivalent improvements in data availability or durability.

A correctly designed replication protocol must account for all three properties rather than relying only on the number of available participants.

---

## 14. Key Formulas

```text
Standard Read-Write Quorum Intersection:

W + R > N


Minimum Quorum Intersection:

max(0, W + R - N)


Write-Write Quorum Intersection:

2W > N


Majority Quorum:

Q = floor(N / 2) + 1


Majority Quorum Failure Tolerance:

f = N - Q

f = floor((N - 1) / 2)


Minimum Participants to Tolerate f Unavailable Nodes:

N = 2f + 1


Read Quorum Failure Tolerance:

N - R


Write Quorum Failure Tolerance:

N - W


Data-Bearing Quorum Intersection:

W_data + R_data > N_data


Guaranteed Data Intersection with K Metadata-Only Witnesses
and Otherwise Unrestricted Quorums:

W + R > N + K
```

---

## 15. Key Takeaways

- Quorums allow operations to complete without waiting for every replica.
- W + R > N guarantees read-write quorum intersection for a fixed replica set.
- Majority quorums require more than half of the participants.
- A majority group requires at least 2f + 1 participants to tolerate f unavailable nodes.
- Incomplete writes can expose versions that have not reached a write quorum.
- Quorum intersection alone does not guarantee monotonic reads or linearizability.
- Blocking read repair can prevent monotonicity violations by propagating observed versions before returning them.
- Non-blocking read repair reduces immediate coordination but permits temporary inconsistencies.
- Witness replicas participate in coordination without necessarily storing complete datasets.
- Voting quorum intersection is not equivalent to data-bearing quorum intersection.
- Metadata-only witnesses cannot reconstruct permanently lost values.
- Quorum availability, data availability, consistency and durability must be considered separately.