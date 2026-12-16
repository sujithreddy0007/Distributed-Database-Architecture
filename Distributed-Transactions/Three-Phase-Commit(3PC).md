# Three-Phase Commit (3PC)

## 1. Introduction

Three-Phase Commit (3PC) is a distributed atomic commitment protocol designed to address the blocking problem of Two-Phase Commit (2PC).

In 2PC, when participants vote YES and enter the PREPARED state, they cannot independently commit or abort if the coordinator fails and the global decision is unknown.

3PC introduces an additional intermediate phase called PRE-COMMIT to reduce this uncertainty and enable non-blocking recovery under specific timing and failure assumptions.

---

## 2. Motivation Behind 3PC

Consider the following failure scenario in 2PC:

```text
Coordinator: CRASHED

Cohort A: PREPARED
Cohort B: PREPARED
Cohort C: PREPARED
```

Participants cannot determine whether:

- All other participants voted YES.
- The coordinator decided to commit.
- The coordinator decided to abort.

Therefore, participants cannot safely make an independent decision.

The fundamental problem is that the PREPARED state can transition directly to either COMMIT or ABORT.

```text
              PREPARED
                  |
         +--------+--------+
         |                 |
       COMMIT            ABORT
```

3PC introduces an intermediate PRE-COMMIT state to separate the voting phase from the final commitment phase.

```text
2PC:

Prepare -> Commit

3PC:

CanCommit -> PreCommit -> DoCommit
```

---

## 3. Phases of Three-Phase Commit

### 3.1 Phase 1 — CanCommit (Voting Phase)

The coordinator asks all participants whether they can commit the transaction.

1. The coordinator sends CAN_COMMIT requests.
2. Each participant validates its local transaction.
3. If successful, the participant persists its prepared state, responds with YES and enters the WAIT state.
4. Otherwise, the participant responds with NO and aborts locally.

```text
Coordinator          Cohort A          Cohort B
     |                   |                 |
     |-- CAN_COMMIT ---->|                 |
     |------------- CAN_COMMIT ----------->|
     |                   |                 |
     |<------ YES -------|                 |
     |<---------------- YES ---------------|
     |                   |                 |
     |                  WAIT              WAIT
```

If any participant votes NO or a required vote times out, the coordinator can abort before entering the PRE-COMMIT phase.

If all participants vote YES, the coordinator proceeds to the next phase.

### 3.2 Phase 2 — PreCommit Phase

After receiving YES votes from all participants, the coordinator durably records its PRE-COMMIT state and sends PRE_COMMIT messages.

1. Participants receive PRE_COMMIT.
2. Participants durably record their PRE-COMMIT state.
3. Participants retain the resources necessary to complete the transaction.
4. Participants send acknowledgements to the coordinator.

```text
Coordinator          Cohort A          Cohort B
     |                   |                 |
Persist PRE-COMMIT       |                 |
     |                   |                 |
     |-- PRE_COMMIT ---->|                 |
     |------------- PRE_COMMIT ----------->|
     |                   |                 |
     |              PRE-COMMIT        PRE-COMMIT
     |                   |                 |
     |<------ ACK -------|                 |
     |<---------------- ACK ---------------|
```

The PRE-COMMIT state indicates that all participants have voted YES.

Unlike the WAIT state, a participant in PRE-COMMIT knows that unanimous agreement to prepare has been achieved.

However, it does not necessarily know whether every other participant has received PRE_COMMIT.

The transaction has not yet been committed.

### 3.3 Phase 3 — DoCommit Phase

After receiving acknowledgements from all participants, the coordinator proceeds with the final commitment.

1. The coordinator durably records the COMMIT decision.
2. Sends DO_COMMIT messages to all participants.
3. Participants commit their local transactions.
4. Participants release locks and other resources.
5. Participants acknowledge the coordinator.

```text
Coordinator          Cohort A          Cohort B
     |                   |                 |
Persist COMMIT           |                 |
     |                   |                 |
     |--- DO_COMMIT ---->|                 |
     |------------- DO_COMMIT ------------>|
     |                   |                 |
     |               COMMITTED         COMMITTED
     |               Release Locks     Release Locks
     |                   |                 |
     |<------ ACK -------|                 |
     |<---------------- ACK ---------------|
```

---

## 4. Transaction State Transitions

### Participant State Machine

```text
                  INITIAL
                     |
           +---------+---------+
           |                   |
        Vote YES            Vote NO
           |                   |
           v                   v
          WAIT               ABORTED
           |
     +-----+------+
     |            |
 PRE_COMMIT     ABORT
     |            |
     v            v
 PRE-COMMIT     ABORTED
     |
  DO_COMMIT
     |
     v
 COMMITTED
```

This represents the simplified normal execution path. Failure recovery requires additional termination rules.

### State Description

| State | Description |
|-------|-------------|
| INITIAL | Participant has not yet voted |
| WAIT | Participant voted YES but does not know whether all others voted YES |
| PRE-COMMIT | Participant knows that all participants voted YES |
| COMMITTED | Transaction has been committed |
| ABORTED | Transaction has been rolled back |

The fundamental difference from 2PC is that the WAIT state cannot directly transition to COMMITTED during normal execution.

The participant must first enter PRE-COMMIT.

---

## 5. Coordinator Failure and Recovery

3PC uses a termination protocol to recover transactions when the original coordinator fails.

A surviving participant can become the new coordinator, collect transaction states from other participants and determine how to complete the transaction.

The following scenarios assume bounded communication delays, no network partitions and sufficient surviving participants.

### Scenario 1: Failure Before PreCommit

```text
Coordinator: CRASHED

Cohort A: WAIT
Cohort B: WAIT
Cohort C: WAIT
```

No participant has entered PRE-COMMIT.

If the recovery protocol establishes that no participant has progressed beyond WAIT, the transaction can be safely aborted.

```text
Final Decision = ABORT
```

### Scenario 2: Failure During PreCommit Dissemination

```text
Coordinator: CRASHED

Cohort A: PRE-COMMIT
Cohort B: WAIT
Cohort C: WAIT
```

Cohort A knows that all participants voted YES.

The new coordinator collects participant states and discovers that the transaction has entered PRE-COMMIT.

In the simplified recovery procedure, it:

1. Sends PRE_COMMIT to the remaining participants.
2. Collects acknowledgements.
3. Proceeds with DO_COMMIT.

```text
Before Recovery:

A = PRE-COMMIT
B = WAIT
C = WAIT

After Synchronizing States:

A = PRE-COMMIT
B = PRE-COMMIT
C = PRE-COMMIT

Final Decision = COMMIT
```

### Scenario 3: Failure After All Participants Enter PreCommit

```text
Coordinator: CRASHED

Cohort A: PRE-COMMIT
Cohort B: PRE-COMMIT
Cohort C: PRE-COMMIT
```

All participants know that unanimous YES votes were received.

A new coordinator can recover the transaction and complete the commitment through the termination protocol.

```text
Final Decision = COMMIT
```

### Scenario 4: Failure During DoCommit Dissemination

```text
Coordinator: CRASHED

Cohort A: COMMITTED
Cohort B: PRE-COMMIT
Cohort C: PRE-COMMIT
```

Since one participant has already committed, the remaining participants must also commit.

The recovery protocol discovers the committed state and completes the transaction.

---

## 6. How 3PC Addresses the Blocking Problem

In 2PC, a participant in the PREPARED state cannot distinguish between a transaction that is ready to commit and one that must abort.

3PC separates this uncertainty into two states:

```text
WAIT:

Participant has voted YES.
Unanimous agreement is not yet known.

PRE-COMMIT:

All participants have voted YES.
Transaction has progressed toward commitment.
```

By introducing PRE-COMMIT, the protocol distributes additional information about transaction progress among participants.

This information allows a new coordinator to recover the transaction without necessarily waiting for the original coordinator to restart.

However, PRE-COMMIT alone is not sufficient to guarantee safe recovery under arbitrary failures.

Participants must follow the termination protocol rather than independently committing or aborting based solely on local timeouts.

---

## 7. Assumptions of Three-Phase Commit

The non-blocking properties of classical 3PC depend on stronger system assumptions than 2PC.

- Bounded network communication delays.
- Bounded processing delays.
- Reliable failure detection under the synchronous system model.
- Crash failures rather than Byzantine failures.
- No arbitrary network partitions.
- Sufficient surviving participants for safe recovery.

Under these assumptions, participants can use timeouts and exchange transaction states to recover from coordinator failures.

These assumptions are difficult to guarantee in real-world distributed systems.

---

## 8. Network Partition Problem

Although 3PC addresses coordinator-related blocking under restricted assumptions, it cannot safely guarantee non-blocking progress during arbitrary network partitions.

Consider the following scenario:

```text
Coordinator sends PRE_COMMIT to Cohort A.

Before sending it to B and C,
a network partition occurs.
```

```text
      Partition 1          Partition 2

      Cohort A             Cohort B
      PRE-COMMIT           WAIT

                           Cohort C
                           WAIT

           X Network Partition X
```

If both partitions independently attempt to complete the transaction using timeout-based decisions:

```text
Partition 1:

Cohort A -> COMMIT

Partition 2:

Cohort B -> ABORT
Cohort C -> ABORT
```

This would violate atomicity.

The problem is that a timeout cannot reliably distinguish between a crashed node and an unreachable node in an asynchronous network.

Therefore, classical 3PC cannot guarantee both atomic commitment safety and non-blocking progress under arbitrary network partitions.

---

## 9. Communication Complexity

For a transaction involving N participants:

```text
CanCommit requests       = N
Participant votes        = N

PreCommit messages       = N
Acknowledgements         = N

DoCommit messages        = N
Final acknowledgements   = N

Total Messages = 6N
```

Message complexity: O(N).

Although both 2PC and 3PC have linear message complexity, 3PC introduces an additional communication round and durable state transitions.

This calculation assumes successful execution with final acknowledgements and excludes retries and recovery communication.

---

## 10. Two-Phase Commit vs. Three-Phase Commit

| Property | 2PC | 3PC |
|----------|-----|-----|
| Number of phases | 2 | 3 |
| Phases | Prepare, Commit | CanCommit, PreCommit, DoCommit |
| Intermediate state | PREPARED | WAIT and PRE-COMMIT |
| Blocking | May block during coordinator failure | Non-blocking under restricted assumptions |
| Coordinator recovery | May require original decision recovery | Can use participant states and a new coordinator |
| Communication cost | 4N messages | 6N messages |
| Network partition safety | Preserves atomicity by potentially blocking | Cannot guarantee both safety and non-blocking progress |
| System assumptions | Weaker timing assumptions | Stronger timing assumptions |
| Implementation complexity | Lower | Higher |
| Transaction latency | Lower | Higher |

---

## 11. Advantages

- Addresses the coordinator-related blocking problem under restricted assumptions.
- Distributes additional transaction progress information among participants.
- Supports recovery through a new coordinator.
- Reduces dependency on the original coordinator's recovery.
- Provides non-blocking atomic commitment under its assumed system model.

## 12. Limitations

- Requires stronger timing and failure assumptions.
- Cannot guarantee safe non-blocking execution during arbitrary network partitions.
- Introduces additional network communication.
- Requires additional durable state transitions.
- Increases transaction latency and implementation complexity.
- Less suitable for unpredictable asynchronous distributed environments.

Modern distributed databases generally prefer consensus-backed transaction coordination over classical 3PC to improve fault tolerance.

---

## 13. Key Takeaways

- 3PC was designed to address the blocking problem of 2PC.
- It introduces an additional PRE-COMMIT phase between voting and commitment.
- The WAIT state indicates that a participant has voted YES but does not know whether all others voted YES.
- The PRE-COMMIT state indicates that unanimous YES votes have been received.
- Participants can use transaction state information and a termination protocol to recover from coordinator failures.
- Non-blocking recovery depends on bounded communication delays and restricted failure assumptions.
- Timeouts alone are insufficient to guarantee safe transaction decisions.
- Classical 3PC cannot guarantee both atomicity and non-blocking progress under arbitrary network partitions.
- The additional phase increases communication overhead and transaction latency.