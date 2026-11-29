# Optimistic Concurrency Control (OCC)

**Optimistic Concurrency Control (OCC)** assumes that transaction conflicts are relatively rare. Instead of locking data throughout transaction execution, transactions execute independently and are validated before committing to ensure that their concurrent execution does not violate serializability.

OCC generally divides transaction execution into three phases:

---

## 1. Read Phase
* The transaction reads data and performs operations in its own private context.
* Changes are not made visible to other transactions during this phase.
* The DBMS tracks:
  * **Read Set (RS):** Data items the transaction reads.
  * **Write Set (WS):** Data items the transaction intends to modify.

---

## 2. Validation Phase
* Before committing, the DBMS checks whether the transaction's read and write sets conflict with other concurrent transactions.
* It verifies whether concurrent execution could violate serializability.
* If a conflict is detected, the transaction is aborted, its private changes are discarded, and it may restart its read phase.
* If validation succeeds, the transaction is allowed to proceed.

---

## 3. Write Phase
* If validation succeeds, the transaction applies its write set to the database and commits.
* The write phase must be coordinated with validation to ensure that another transaction cannot invalidate the checks while the transaction is committing.

---

## OCC Validation Approaches

* **Backward-oriented validation:** Checks the current transaction against transactions that have already committed during its read phase.
* **Forward-oriented validation:** Checks the current transaction against transactions that are still executing or being validated, preventing conflicts with their future writes.

---

## Advantages & Limitations

* **Advantages:** Avoids locking data throughout the read phase, reducing lock contention and blocking when conflicts are rare.
* **Limitations:** Conflicting transactions may need to restart, wasting computation. If conflicts are frequent, retries can significantly reduce performance.

> **Note:** OCC still requires a short, coordinated validation/write critical section to ensure transactions commit safely.