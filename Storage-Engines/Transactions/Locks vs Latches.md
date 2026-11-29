Locks vs Latches
================

1\. Introduction
----------------

Databases need synchronization at two different levels:

*   **Logical level:** Ensuring transactions don't interfere with each other in ways that violate correctness.
    
*   **Physical level:** Ensuring in-memory data structures aren't corrupted when multiple threads access them simultaneously.
    

To handle these two problems, databases use **Locks** and **Latches**.

> **Locks protect logical data and transaction correctness, whereas latches protect physical in-memory structures.**

2\. Locks
---------

**Locks** are synchronization mechanisms used to coordinate concurrent transactions accessing logical data objects such as rows, keys, tables, or ranges.

Their primary purpose is to control concurrent access and maintain transaction isolation.

### Example

Consider a bank account with a balance of ₹1,000.

*   Transaction T1 wants to withdraw ₹200.
    
*   Transaction T2 wants to withdraw ₹300.
    

If both transactions attempt to modify the same account concurrently, the database needs to coordinate their access.

1.  T1 acquires an **Exclusive (X) Lock** on the account.
    
2.  T1 updates the balance from ₹1,000 to ₹800.
    
3.  T2 requests an X Lock on the same account but must wait because T1 holds it.
    
4.  T1 commits and releases the lock.
    
5.  T2 acquires the lock and proceeds according to the concurrency-control protocol.
    

The lock ensures that conflicting transactions are appropriately coordinated.

### Characteristics of Locks

*   Protect logical database objects such as rows, keys, ranges and tables.
    
*   Managed by transaction concurrency-control mechanisms, typically a lock manager.
    
*   Used to coordinate concurrent transactions.
    
*   Often held for relatively long durations, depending on the isolation level and locking protocol.
    
*   Can be shared (S) or exclusive (X), among other lock modes.
    

3\. Latches
-----------

**Latches** are lightweight synchronization mechanisms used to protect physical data structures in memory from concurrent access that could cause corruption.

They protect internal storage-engine structures such as:

*   B-tree pages
    
*   Page metadata
    
*   Slot directories
    
*   Buffer pool structures
    
*   Internal pointers and page links
    

### Example: Concurrent B-tree Inserts

Suppose two database threads are inserting keys 25 and 35 into the same B-tree leaf page.

{\`B-tree Leaf Page+-----------------------------+| 10 | 20 | 30 | 40 | 50 |+-----------------------------+

Thread T1 -> Insert 25Thread T2 -> Insert 35\`}

If both threads modify the page simultaneously without synchronization, they might:

*   Overwrite each other's changes.
    
*   Corrupt the page's slot directory.
    
*   Modify pointers inconsistently.
    
*   Leave the page in an invalid intermediate state.
    

To prevent this, the storage engine typically acquires an **Exclusive Latch** on the page while modifying it.

1.  T1 acquires the page latch.
    
2.  T1 safely inserts key 25.
    
3.  T1 releases the latch.
    
4.  T2 acquires the latch.
    
5.  T2 safely inserts key 35.
    
6.  T2 releases the latch.
    

The latch ensures that the physical page structure remains valid while modifications take place.

### Characteristics of Latches

*   Protect physical in-memory structures.
    
*   Commonly operate at page or internal structure level.
    
*   Usually held for very short durations.
    
*   Lightweight compared with transaction locks.
    
*   Used by storage-engine threads to safely manipulate internal structures.
    

4\. Locks vs Latches
--------------------

AspectLocksLatchesPrimary purposeTransaction correctnessPhysical structure integrityProtectLogical dataIn-memory structuresExamplesRows, keys, ranges, tablesB-tree pages, pointers, slot directoriesConcernTransaction conflicts and isolationConcurrent physical accessDurationOften longer, potentially transaction-longUsually very shortManaged byLock manager / concurrency-control mechanismsStorage engine synchronization mechanismsWeightRelatively heavyweightLightweightTypical usePrevent conflicting transactional operationsPrevent concurrent physical modificationsScopeTransactionalThread-level synchronization

5\. Why Do We Need Both?
------------------------

A database has to solve two independent problems.

### Problem 1: Logical correctness

Suppose two transactions try to withdraw money from the same account.

The database needs to coordinate them so that their operations don't violate the required transaction isolation guarantees.

**Locks** (when using a locking protocol) help solve this problem.

### Problem 2: Physical integrity

Suppose two threads attempt to insert different keys into the same B-tree page simultaneously.

Even if their transactions don't logically conflict, their physical page modifications might interfere with each other.

**Latches** (or other physical synchronization mechanisms) help solve this problem.

Therefore, locks and latches serve different purposes and are not interchangeable.

6\. Can a Database Use Locks Without Latches?
---------------------------------------------

A database might use concurrency-control techniques such as MVCC, Optimistic Concurrency Control (OCC), or Timestamp Ordering that reduce or eliminate the need for traditional transaction locks in certain operations.

However, the storage engine still needs some form of physical synchronization to safely manipulate shared in-memory structures.

This could be:

*   Latches
    
*   Mutexes
    
*   Atomic operations
    
*   Specialized lock-free data structures
    

Therefore, eliminating transaction locks does not automatically eliminate the need for physical synchronization.

7\. Key Takeaway
----------------

*   **Locks → Protect logical data and transaction correctness.**
    
*   **Latches → Protect physical in-memory structures.**
    

A lock may be held throughout a transaction, depending on the protocol, whereas a latch is generally held only for the short duration needed to safely access or modify an internal structure.