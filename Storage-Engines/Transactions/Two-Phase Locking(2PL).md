**Two-Phase Locking (2PL)**
===========================

**Two-Phase Locking (2PL)** is a pessimistic concurrency control protocol used in databases to guarantee **conflict serializability**. It controls when transactions acquire and release locks on data items to ensure that concurrent execution does not produce conflicting, non-serializable schedules.

Instead of allowing transactions to execute freely and checking conflicts afterward, transactions acquire locks before accessing data and coordinate with other transactions when conflicts occur.

**1\. Types of Locks**
----------------------

2PL primarily uses two types of locks:

### **Shared Lock (S) – Read Lock**

*   Acquired when a transaction wants to read a data item.
    
*   Multiple transactions can hold shared locks on the same data item simultaneously.
    
*   A transaction holding an S-lock cannot modify that data item unless it upgrades to an exclusive lock.
    

### **Exclusive Lock (X) – Write Lock**

*   Acquired when a transaction wants to modify a data item.
    
*   Only one transaction can hold an X-lock on a data item at a time.
    
*   No other transaction can simultaneously hold either an S-lock or X-lock on that item.
    

### **Lock Compatibility Matrix**

Requested / Existing

Shared (S)

Exclusive (X)

Shared (S)

Compatible

Blocked

Exclusive (X)

Blocked

Blocked

Multiple readers can access the same data simultaneously, but a writer requires exclusive access.

**2\. The Two Phases of 2PL**
-----------------------------

2PL divides lock management during a transaction into two phases.

**Phase 1: Growing (Expanding) Phase**

*   The transaction can acquire new locks.
    
*   It can upgrade locks (e.g., S-lock to X-lock), if permitted.
    
*   It cannot release any locks.
    

Lock point

The moment the transaction acquires its last lock.

**Phase 2: Shrinking Phase**

*   The transaction can release locks.
    
*   It can downgrade locks (e.g., X-lock to S-lock), if permitted.
    
*   It cannot acquire any new locks.
    

The lock point is the boundary between the growing and shrinking phases. Once a transaction releases its first lock, it cannot acquire any new locks.

**3\. Example of 2PL**
----------------------

Suppose T1 needs to read A, update B, and then read C.

Transaction T1

Acquire S(A)

Read A

Acquire X(B)

Write B

Lock point

Last lock acquired

Release S(A)

Release X(B)

T1 cannot acquire S(C) here!

If T1 acquires S(A) and X(B), then releases S(A), it has entered the shrinking phase. It cannot subsequently acquire S(C), because acquiring a new lock after releasing one violates 2PL.

Even if the transaction hasn't committed, it cannot acquire a new lock after beginning to release locks under basic 2PL.

**4\. How 2PL Prevents Conflicts**
----------------------------------

Suppose two transactions access the same data item X.

T1

Requests X-lock on X → granted

Writes X → releases lock later

T2

Requests S-lock on X → blocked while T1 holds X-lock

Waits until T1 releases the lock

Because T2 cannot access X while T1 holds the incompatible lock, their conflicting operations are ordered.

This lock ordering ensures that the schedule is **conflict-serializable**. The resulting execution can be represented as an equivalent serial execution of transactions.

kiwix.drnathanhutchins.com

**5\. Variants of 2PL**
-----------------------

Different variants of 2PL modify when locks can be released, primarily to improve recoverability and avoid dirty reads/writes.

Variant

Rule

Key property

**Basic 2PL**

Locks acquired in growing phase and released in shrinking phase.

Guarantees conflict serializability.

**Strict 2PL (S2PL)**

Holds all X-locks until commit or abort.

Prevents dirty writes and cascading aborts.

**Rigorous 2PL**

Holds all S and X locks until commit or abort.

All locks are released at transaction completion.

**Conservative (Static) 2PL**

Acquires all required locks before execution begins.

Prevents deadlocks caused by lock waiting.

Strict 2PL (S2PL)

In Strict 2PL, a transaction holds its exclusive locks until it commits or aborts. Shared locks may still be released earlier, after the shrinking phase begins.

This makes recovery easier because other transactions cannot overwrite or read certain uncommitted data in ways that cause cascading aborts.

Rigorous 2PL

Rigorous 2PL holds both shared and exclusive locks until transaction completion. This is stricter than Strict 2PL.

Conservative 2PL

The transaction requests all the locks it needs before execution. If all locks are unavailable, it waits without acquiring any of them. This avoids deadlocks caused by lock waiting, but requires knowing the required locks in advance.

**6\. Deadlocks in 2PL**
------------------------

2PL can cause deadlocks because transactions may wait for each other's locks.

T1

Holds X(A)

Waits for X(B)

T2

Holds X(B)

Waits for X(A)

T1 waits for T2, and T2 waits for T1

Deadlock!

*   T1 locks A and requests B.
    
*   T2 locks B and requests A.
    
*   Neither can proceed because each is waiting for the other.
    

2PL guarantees conflict serializability, but it does not prevent deadlocks.

DBMSs handle deadlocks through techniques such as:

*   **Deadlock detection:** Detect cycles in the wait-for graph and abort a transaction.
    
*   **Deadlock prevention:** Use schemes such as Wait-Die or Wound-Wait.
    
*   **Timeouts:** Abort transactions that wait beyond a configured threshold.
    

**7\. Advantages and Limitations**
----------------------------------

Advantages

Limitations

Guarantees conflict serializability.

Transactions may block each other.

Prevents conflicting operations from executing unsafely.

Deadlocks can occur.

Strict 2PL simplifies recovery.

Lock management adds overhead.

Supports concurrent access through shared locks.

Lock contention may reduce throughput.

**Remember: 2PL is about the order in which locks are acquired and released, not about transaction execution being split into two separate stages of computation.**

The fundamental rule is:

*   Growing → Acquire locks, release none.
    
*   Shrinking → Release locks, acquire none.