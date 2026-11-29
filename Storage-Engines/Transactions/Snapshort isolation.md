# Snapshot Isolation (SI)

**Snapshot Isolation (SI)** is a transaction isolation technique in which each transaction reads a consistent snapshot of the database as it existed at a particular point in time, typically when the transaction begins (or when it first establishes its snapshot, depending on the implementation).

Instead of blocking readers whenever another transaction modifies data, the DBMS maintains multiple versions of data using techniques such as **MVCC (Multi-Version Concurrency Control)**.

> **The Core Idea:** A transaction reads a consistent version of the database from its snapshot, rather than seeing ongoing changes made by other transactions.

---

## 1. How Snapshot Isolation Works

When a transaction begins:
* It gets a logical snapshot of committed data as of a particular point in time.
* It reads versions that were committed before its snapshot was established.
* It does not see modifications committed by other transactions after its snapshot was established.
* It can see its own changes.
* The DBMS preserves older versions as needed so that transactions can continue reading them.

Snapshot isolation is commonly implemented using **MVCC**, where multiple versions of a row can coexist.

---

## 2. Example: How Snapshot Isolation Works

Suppose a bank account has a balance of `₹1,000`.

* **Initial database state:** Balance = `₹1,000` (Committed version `V1`)
* **Transaction T1:** Snapshot sees `₹1,000` $\rightarrow$ Updates to `₹800`
* **Transaction T2:** Snapshot sees `₹1,000` $\rightarrow$ Updates to `₹700`

Assume **T1** and **T2** begin concurrently and establish their snapshots before either commits:

1. **T1** reads `₹1,000` and plans to update the balance to `₹800`.
2. **T2** also reads `₹1,000` and plans to update the balance to `₹700`.
3. **T1** commits its change to `₹800`.
4. **T2** attempts to commit its change.

Under a common snapshot-isolation implementation with **first-committer-wins** conflict detection, **T2** cannot commit because **T1** has already committed a modification to the same row after **T2**'s snapshot was established:

* **T1** $\rightarrow$ `COMMIT`
* **T2** $\rightarrow$ `ABORT` *(write conflict)*
* **Final balance** = `₹800`

**T2** must retry if appropriate, and on a new snapshot it can see the updated balance of `₹800`.

---

## 3. How MVCC Supports Snapshot Isolation

Snapshot isolation is commonly implemented using **Multi-Version Concurrency Control (MVCC)**. Instead of overwriting a row immediately, the DBMS maintains different versions of that row.

### Account Balance Versions

| Version | Balance | Description |
| :--- | :--- | :--- |
| **V1** | `₹1,000` | Older committed version |
| **V2** | `₹800` | Newer committed version |
| **V3** | `₹700` | Uncommitted / conflicting version in T2's attempt |

The DBMS determines which version a transaction can see based on transaction visibility rules and commit timestamps or equivalent metadata:
* Older transactions may continue reading an older committed version.
* Newer transactions can see newer committed versions.
* Uncommitted changes made by other transactions are not visible.
* Old versions can eventually be garbage-collected when no active transaction needs them.

*(Note: This representation is conceptual; actual MVCC implementations differ in how versions are stored, tracked, and cleaned up.)*

---

## 4. Snapshot Isolation vs. Serializability

Snapshot Isolation **does not guarantee full serializability**.

It prevents many common anomalies, such as dirty reads and nonrepeatable reads, and generally provides a stable snapshot for range queries. However, it can still allow **write skew**, where two transactions modify different rows based on the same snapshot, violating a shared invariant.

### Write Skew Example
Suppose two doctors are on call, and **at least one doctor must remain on call**.

**Initial State:**

| Doctor | On-call status |
| :--- | :--- |
| **A** | On |
| **B** | On |

**Two concurrent transactions:**
* **T1** checks that **B** is on call, then turns **A** off.
* **T2** checks that **A** is on call, then turns **B** off.

Both transactions read the same snapshot in which both doctors are on call. They modify different rows, so under common snapshot-isolation rules, neither necessarily encounters a write-write conflict.

**After both commit:**

| Doctor | On-call status |
| :--- | :--- |
| **A** | Off |
| **B** | Off |

The invariant is violated, even though both transactions individually made decisions based on a valid snapshot. This is why Snapshot Isolation and Serializable Isolation are not equivalent. Serializable isolation must prevent executions that cannot be explained by a serial ordering.

---

## 5. Advantages and Limitations

| Advantages | Limitations |
| :--- | :--- |
| Readers generally don't block writers, and writers generally don't block readers. | Write-write conflicts can cause transaction aborts. |
| Transactions get a consistent view of the database. | Write skew can violate invariants. |
| Avoids dirty reads and many read anomalies. | Version storage and cleanup introduce overhead. |
| Useful for long-running read transactions. | Does not guarantee serializability by itself. |

---

## 6. Quick Summary

* **Snapshot Isolation (SI):** Each transaction reads from a consistent snapshot of committed data.
* **MVCC:** Common mechanism used to maintain multiple row versions and support snapshots.
* **Read behavior:** Reads generally don't block writes, and reads don't see other transactions' later commits.
* **Write conflicts:** Common SI implementations abort a transaction when concurrent transactions attempt conflicting writes to the same row.
* **Write skew:** SI can still allow anomalies involving different rows.
* **Serializable:** Stronger guarantee that prevents write-skew executions that violate serializability.

> **Remember:** Snapshot Isolation gives a stable snapshot, but a stable snapshot alone doesn't guarantee serializable execution.