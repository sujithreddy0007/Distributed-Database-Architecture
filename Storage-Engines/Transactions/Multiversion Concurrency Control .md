# Multiversion Concurrency Control (MVCC)

**Multiversion Concurrency Control (MVCC)** is a concurrency-control technique in which the database maintains multiple versions of a data item instead of overwriting its existing value immediately. It allows concurrent transactions to read older committed versions while other transactions modify the same data.

---

## 1. How MVCC Works

* **Multiple Versions:** When a transaction modifies a record, the DBMS creates or maintains a new version rather than immediately replacing the version being read by other transactions.
* **Transaction IDs / Timestamps:** Versions are associated with transaction IDs or timestamps to determine their visibility to transactions.
* **Committed vs. Uncommitted Versions:** MVCC tracks the visibility and status of versions so transactions can read appropriate committed data according to their isolation level.
* **Version Visibility:** A transaction reads a version that is visible according to its snapshot or isolation rules, and may also see its own modifications.
* **Version Cleanup:** Older versions are eventually removed when they are no longer needed by active transactions.

---

## 2. Example

Suppose a row contains a bank balance of `₹1,000`.

| Version | Balance | Status |
| :--- | :--- | :--- |
| **V1** | ₹1,000 | Committed |
| **V2** | ₹800 | Uncommitted (`T1`'s modification) |

* **T1** updates the balance from `₹1,000` to `₹800`.
* While **T1** is still running, **T2** reads the balance.
* **T2** can continue reading the committed version **V1** (`₹1,000`), depending on the isolation level and visibility rules.
* Once **T1** commits, **V2** becomes visible to transactions whose visibility rules allow them to see that commit.

> **Note:** Readers can often continue reading older versions without waiting for the writer to complete.

---

## 3. MVCC and Snapshot Isolation

MVCC is commonly used to implement **Snapshot Isolation (SI)**, where each transaction reads a consistent snapshot of committed data.

* Transactions read versions visible in their snapshot.
* Readers generally don't block writers, and writers generally don't block readers.
* Concurrent writes to the same row may result in a write conflict and transaction abort.
* MVCC alone does not guarantee serializability; **write skew** can still occur under Snapshot Isolation.

---

## 4. How MVCC Reduces Contention

Traditional locking approaches may block readers when writers hold locks on data. With MVCC, readers can access older committed versions while writers produce newer versions.

This reduces read-write blocking, particularly in read-heavy workloads, but does not eliminate all locks or coordination. Write-write conflicts, commit coordination, and other operations may still require synchronization.

---

## 5. Limitations

* **Storage overhead:** Multiple versions consume additional storage.
* **Version cleanup:** Old versions must be garbage-collected or vacuumed when no longer needed.
* **Long-running transactions:** They may retain old snapshots, preventing obsolete versions from being cleaned up.
* **Write conflicts:** Concurrent transactions modifying the same data may be aborted.
* **Isolation limitations:** MVCC does not automatically guarantee serializable execution.

---

## 6. Summary

* MVCC maintains multiple versions of records.
* Versions are associated with transaction IDs or timestamps.
* Transactions read versions based on visibility rules.
* Readers can often access older committed versions while writers modify data.
* Snapshot Isolation is commonly implemented using MVCC.
* MVCC reduces contention but introduces version-management overhead and does not inherently guarantee serializability.