# Read and Write Anomalies

When multiple transactions execute concurrently, their operations can interfere with each other and produce unexpected results. These problems are called **read and write anomalies**. They occur when concurrency control fails to properly coordinate transactions.

---

## 1. Read Anomalies

Read anomalies occur when a transaction observes data in an inconsistent or unexpected manner due to concurrent transactions.

### 1.1 Dirty Read
A **dirty read** occurs when a transaction reads data modified by another transaction that has not yet committed.

**Example:**
* **T1** updates a user's address from `Address A` to `Address B`, but hasn't committed.
* **T2** reads `Address B`.
* **T1** aborts and rolls back, restoring `Address A`.

`T2` has read a value that was never committed and ultimately never became a valid committed state.

### 1.2 Nonrepeatable Read (Fuzzy Read)
A **nonrepeatable read** occurs when a transaction reads the same row twice but gets different values because another transaction modified and committed that row in between.

**Example:**
* **T1** reads a user's balance as `$500`.
* **T2** updates the balance to `$700` and commits.
* **T1** reads the same row again and sees `$700`.

The same row produced different results within `T1`'s execution.

### 1.3 Phantom Read
A **phantom read** occurs when a transaction executes the same range query twice but gets a different set of rows because another transaction inserted, deleted, or modified rows matching the query condition.

**Example:**
* **T1** queries all employees with salary greater than `$50,000` and gets `10` rows.
* **T2** inserts an employee with a salary of `$60,000` and commits.
* **T1** executes the same query again and gets `11` rows.

The newly appearing row is called a **phantom row**.

> **Note:** Nonrepeatable read concerns changes to an existing row's values; phantom read concerns changes to the result set of a range or predicate query.

---

## 2. Write Anomalies

Write anomalies occur when concurrent transactions interfere with each other's modifications, resulting in lost changes or violations of data integrity.

### 2.1 Lost Update
A **lost update** occurs when two transactions read the same initial value and independently update it, causing one transaction's modification to overwrite the other's.

**Example:** `V = 100`
* **T1** reads `V = 100` and updates it to `150`.
* **T2** reads `V = 100` and updates it to `200`.
* **T1** commits `V = 150`.
* **T2** commits `V = 200`.

> **Warning:** `T1`'s update is lost because `T2` overwrites its result. The final value is `200` instead of reflecting both updates.

### 2.2 Dirty Write
A **dirty write** occurs when a transaction overwrites a value written by another transaction that has not yet committed.

**Example:**
* **T1** updates `V` from `100` to `150` but hasn't committed.
* **T2** overwrites `V` with `200` based on `T1`'s uncommitted value and writes it.
* **T1** aborts.

`T2` has overwritten an uncommitted value. This can make rollback and recovery difficult because transactions' modifications are dependent on uncommitted state.

### 2.3 Write Skew
**Write skew** occurs when two concurrent transactions read the same shared state, independently modify different records, and both commit, causing a violation of a global invariant.

**Example:**
Suppose two accounts must maintain the invariant:

$$A_1 + A_2 \geq 0$$

**Initially:**
* `A1` = `$100`
* `A2` = `$150`
* **Total** = `$250`

Both transactions independently withdraw `$200` from separate accounts:
* **T1** reads both accounts and withdraws `$200` from `A1` $\rightarrow$ `A1 = -$100`.
* **T2** reads both accounts and withdraws `$200` from `A2` $\rightarrow$ `A2 = -$50`.

Both transactions independently believe the invariant is preserved based on the initial total. After both commit:

$$A_1 + A_2 = -100 + (-50) = -150$$

> **Warning:** The invariant is violated even though neither transaction modified the same record.

---

## 3. Summary

| Anomaly | What happens? |
| :--- | :--- |
| **Dirty Read** | Reads uncommitted data from another transaction. |
| **Nonrepeatable Read** | Reads the same row twice but gets different values. |
| **Phantom Read** | Repeated range queries return different sets of rows. |
| **Lost Update** | One transaction overwrites another transaction's update. |
| **Dirty Write** | A transaction overwrites another transaction's uncommitted modification. |
| **Write Skew** | Concurrent modifications to different records violate a shared invariant. |