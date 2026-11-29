# Pessimistic Concurrency Control

**Pessimistic Concurrency Control** assumes that transaction conflicts are possible and handles them during execution, rather than waiting until the transaction is about to commit to detect them.

It prevents conflicting operations from violating transaction ordering by blocking or aborting transactions. One approach is **Timestamp Ordering**, which achieves concurrency control without using locks.

---

## 1. Timestamp Ordering

In **Timestamp Ordering**, every transaction receives a unique timestamp (`TS`) when it starts:
* An **older transaction** has a smaller timestamp.
* A **newer transaction** has a larger timestamp.
* The DBMS ensures that the execution is equivalent to a serial execution in timestamp order.

For every data item `X`, the DBMS maintains:

| Timestamp | Meaning |
| :--- | :--- |
| **Read Timestamp (`RTS`)** | Largest timestamp of any transaction that successfully read `X`. |
| **Write Timestamp (`WTS`)** | Largest timestamp of any transaction that successfully wrote `X`. |

These timestamps help determine whether a new read or write operation can safely execute.

---

## 2. Timestamp Ordering Rules

Assume transaction `T` has timestamp `TS(T)` and wants to access data item `X`.

### `Read(X)` Rules
* If `TS(T) < WTS(X)`, the read is **rejected** and `T` is **aborted** because a newer transaction has already written `X`. Allowing `T` to read would violate the timestamp order.
* Otherwise, the read is **allowed**, and `RTS(X)` is updated to `max(RTS(X), TS(T))`.

### `Write(X)` Rules
* If `TS(T) < RTS(X)`, the write is **rejected** and `T` is **aborted** because a newer transaction has already read `X`.
* If `TS(T) < WTS(X)`, the write is **outdated**. In the basic timestamp-ordering protocol, `T` is **aborted**; with the **Thomas Write Rule**, the obsolete write can instead be **ignored**.
* Otherwise, the write is **allowed**, and `WTS(X)` is updated to `TS(T)`.

---

## 3. Example

Suppose:
* **T1** $\rightarrow$ `TS = 10` *(older)*
* **T2** $\rightarrow$ `TS = 20` *(newer)*

**Initially:**

| Data item `X` | `RTS(X)` | `WTS(X)` |
| :--- | :--- | :--- |
| **X** | 0 | 0 |

**Scenario:**
1. **T2** writes `X`. The write is allowed, and `WTS(X) = 20`.
2. **T1** attempts to read `X`.
3. Since `TS(T1) = 10 < WTS(X) = 20`, **T1 is aborted**.

`T1` is aborted because it is older than the transaction that already wrote `X`. Allowing `T1` to read this newer write would violate the required timestamp order.

---

## 4. Thomas Write Rule

The **Thomas Write Rule** optimizes timestamp ordering by allowing obsolete writes to be ignored instead of aborting the transaction.

When `T` attempts to write `X`:
* If `TS(T) < RTS(X)`, **abort** `T`.
* If `TS(T) < WTS(X)`, **ignore** the write because a newer write has already superseded it.
* Otherwise, **execute** the write and update `WTS(X)`.

The Thomas Write Rule avoids unnecessary transaction aborts by discarding outdated writes that can no longer affect the final database state.

---

## 5. Advantages and Limitations

| Advantages | Limitations |
| :--- | :--- |
| No locks are required in basic timestamp ordering. | Transactions may be repeatedly aborted. |
| No deadlocks caused by lock waiting. | High contention can increase retries. |
| Enforces a serial order based on timestamps. | Long transactions may be more likely to abort. |
| Thomas Write Rule can reduce unnecessary aborts. | Timestamp tracking adds overhead. |

> **Remember:** Timestamp Ordering doesn't make conflicting transactions wait for locks; it enforces transaction order by allowing or aborting operations based on timestamps.