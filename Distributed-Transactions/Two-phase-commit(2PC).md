# Two-Phase Commit (2PC)

## 1. Introduction

Two-Phase Commit (2PC) is a distributed atomic commitment protocol that ensures all participants involved in a distributed transaction either commit or abort the transaction.

Consider a transaction that transfers 200 between accounts stored on different nodes.

```text
Node A: X = 1000
Node B: Y = 500

Transaction:
X = X - 200
Y = Y + 200
```

If Node A commits but Node B aborts, the transaction violates atomicity.

2PC prevents such conflicting outcomes by coordinating the transaction decision across all participants.

---

## 2. Components of 2PC

```text
                Coordinator
                     |
         +-----------+-----------+
         |           |           |
      Cohort A    Cohort B    Cohort C
```

### Coordinator

- Initiates the commitment protocol.
- Collects votes from all participants.
- Determines and persists the global transaction decision.
- Communicates the decision to participants.

### Cohorts (Participants)

- Execute their local transaction operations.
- Determine whether they can commit.
- Maintain transaction locks and durable recovery information.
- Commit or abort according to the global decision.

---

## 3. Phases of Two-Phase Commit

### 3.1 Prepare Phase (Voting Phase)

The coordinator asks all participants whether they are ready to commit.

1. The coordinator sends PREPARE requests.
2. Each participant validates its local transaction.
3. If successful, the participant durably records its PREPARED state and responds with YES.
4. Otherwise, the participant responds with NO and aborts locally.

```text
Coordinator         Cohort A         Cohort B
     |                  |                |
     |--- PREPARE ----->|                |
     |------------- PREPARE ------------>|
     |                  |                |
     |             PREPARED         PREPARED
     |                  |                |
     |<----- YES -------|                |
     |<------------- YES ----------------|
```

After voting YES, a participant cannot independently commit or abort. It must wait for the global decision.

### 3.2 Commit Phase (Decision Phase)

The coordinator determines the outcome based on the received votes.

```text
All participants vote YES -> COMMIT

Any participant votes NO  -> ABORT

Required vote times out   -> ABORT
                             (if not already committed)
```

The coordinator durably records the decision before communicating it to participants.

```text
Coordinator         Cohort A         Cohort B
     |                  |                |
Persist COMMIT          |                |
     |                  |                |
     |---- COMMIT ----->|                |
     |------------- COMMIT ------------->|
     |                  |                |
     |             Commit Locally   Commit Locally
     |             Release Locks   Release Locks
     |                  |                |
     |<------ ACK ------|                |
     |<------------- ACK ----------------|
```

If the decision is ABORT, all participants roll back their local operations and release their resources.

---

## 4. Transaction State Transitions

### Coordinator State Machine

```text
               INITIAL
                  |
                  v
           WAITING FOR VOTES
                  |
         +--------+--------+
         |                 |
      All YES         NO / Timeout
         |                 |
         v                 v
      COMMIT             ABORT
```

### Participant State Machine

```text
               INITIAL
                  |
         +--------+--------+
         |                 |
      Vote YES          Vote NO
         |                 |
         v                 v
      PREPARED           ABORTED
         |
    +----+----+
    |         |
  COMMIT    ABORT
    |         |
    v         v
COMMITTED   ABORTED
```

The PREPARED state represents a durable promise that the participant can commit if instructed.

---

## 5. Role of Durable Transaction Logs

Both the coordinator and participants maintain durable transaction logs to recover their states after failures.

### Participant

The participant must persist its PREPARED state and necessary recovery information before sending YES.

```text
Persist PREPARED -> Send YES
```

This ensures that the participant can honor its commitment promise even after restarting.

### Coordinator

The coordinator must persist the final decision before communicating it.

```text
Persist COMMIT -> Send COMMIT
```

If the coordinator crashes after sending COMMIT to some participants, it can recover the original decision from its log and notify the remaining participants.

Once a COMMIT decision is durably recorded, it cannot be changed to ABORT.

---

## 6. Coordinator Failure Scenarios

### Scenario 1: Failure Before Prepare

```text
Coordinator: CRASHED

Cohort A: INITIAL
Cohort B: INITIAL
```

Participants have not voted YES. Therefore, they can safely abort their local transactions.

### Scenario 2: Failure After Participants Vote YES

```text
Coordinator: CRASHED

Cohort A: PREPARED
Cohort B: PREPARED
```

Participants do not know whether the coordinator has decided to commit or abort.

They cannot independently determine the transaction outcome and may remain blocked.

### Scenario 3: Failure After Persisting COMMIT

```text
Coordinator Log: COMMIT

Coordinator: CRASHED

Cohort A: PREPARED
Cohort B: PREPARED
```

The transaction outcome has already been determined.

After recovery, the coordinator reads its durable log and retransmits the COMMIT decision.

### Scenario 4: Failure During Commit Dissemination

```text
Coordinator: CRASHED

Cohort A: COMMITTED
Cohort B: PREPARED
```

Cohort B must eventually commit because Cohort A has already committed.

If B learns the authoritative decision from A through a termination protocol, it can commit without waiting for the coordinator to recover.

---

## 7. Participant Failure Scenarios

| Failure Scenario | Recovery |
|------------------|----------|
| Before entering PREPARED | Participant can safely abort |
| After voting YES | Recover the global decision before proceeding |
| During local commit | Complete commit using recovery information |
| After committing but before ACK | Handle retransmitted COMMIT idempotently |

If a participant fails before the coordinator receives its YES vote, the coordinator may abort the transaction after a timeout, provided no final commit decision exists.

---

## 8. Blocking Problem and Uncertainty Period

2PC is a blocking protocol because participants in the PREPARED state cannot independently determine the transaction outcome.

```text
Vote YES                              Final Decision
    |                                       |
    v                                       v
 PREPARED --------------------------> COMMIT / ABORT
          <--- Uncertainty Period --->
```

### Why Can't Participants Independently Abort?

The coordinator might have already instructed another participant to commit.

Independently aborting would violate atomicity.

### Why Can't Participants Independently Commit?

Another participant might have voted NO, causing the coordinator to decide ABORT.

Independently committing would also violate atomicity.

### Consequences

- Transaction locks may remain held.
- Conflicting transactions may be blocked.
- Transaction latency increases.
- System throughput decreases.
- Availability of affected records is reduced.

The participant is not in an undefined state. It is in a well-defined PREPARED state but is uncertain about the global transaction outcome.

This blocking problem is the primary motivation behind Three-Phase Commit (3PC).

---

## 9. Termination Protocol

When the coordinator becomes unavailable, participants may communicate with other participants to determine the transaction outcome.

| Discovered Participant State | Decision |
|------------------------------|----------|
| COMMITTED | Commit |
| ABORTED | Abort |
| Definitively voted NO | Abort |
| All reachable participants are PREPARED | Remain blocked if the decision is unknown |

Termination protocols can resolve certain failure scenarios but cannot completely eliminate the blocking problem of 2PC.

---

## 10. Atomic Commitment vs. Consensus

| Property | Atomic Commitment | Consensus |
|----------|-------------------|-----------|
| Objective | Agree on commit or abort | Agree on a proposed value |
| Agreement | All participants must vote YES to commit | Typically quorum-based |
| Individual rejection | A NO vote prevents commit | A single rejection generally does not prevent agreement |
| Examples | 2PC, 3PC | Raft, Paxos |

Consensus can be used to replicate coordinator state and improve fault tolerance, but it does not eliminate the requirement for every transaction participant to prepare successfully.

---

## 11. Communication Complexity

For a transaction involving N participants:

```text
Prepare requests    = N
Participant votes   = N
Decision messages   = N
Acknowledgements    = N

Total Messages = 4N
```

Message complexity: O(N).

This assumes a successful execution with final acknowledgements and excludes retries and recovery messages.

---

## 12. Advantages

- Guarantees distributed atomic commitment.
- Relatively simple protocol.
- Supports crash recovery through durable logs.
- Can be combined with different concurrency control mechanisms.
- Prevents conflicting final transaction decisions.

## 13. Limitations

- Blocking during certain coordinator failures and network partitions.
- Requires unanimous agreement to commit.
- Increased network communication overhead.
- Longer lock-holding duration.
- Reduced availability during failures.
- Does not independently guarantee isolation or serializability.

---

## 14. Key Takeaways

- 2PC consists of the Prepare Phase and Commit Phase.
- All participants must vote YES before the coordinator can commit.
- Participants must persist their PREPARED state before voting YES.
- The coordinator must persist its decision before communicating it.
- Prepared participants cannot independently commit or abort.
- Durable logs preserve transaction decisions across failures.
- 2PC prioritizes atomicity over progress during certain failures.
- Consensus-based coordinator replication can reduce coordinator dependency.
- The blocking problem motivated the development of Three-Phase Commit.