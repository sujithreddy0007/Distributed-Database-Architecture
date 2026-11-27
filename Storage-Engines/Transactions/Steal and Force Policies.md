# Transactions – Steal and Force Policies

DBMSs use **Steal/No-Steal** and **Force/No-Force** policies to control when modified pages in the buffer pool (memory) can be written to the database files on disk. These policies directly influence the recovery mechanisms required after a crash.

---

## 1. Steal vs. No-Steal

* **Steal Policy:** Allows the DBMS to flush a dirty page to disk even if the transaction that modified it has not yet committed. This is useful when the buffer pool needs to free memory frames. However, if the transaction aborts or a crash occurs before commit, the uncommitted changes already written to disk must be reverted using **Undo**.
* **No-Steal Policy:** Prevents the DBMS from flushing pages containing uncommitted transaction changes to the main database files. This avoids having to undo uncommitted changes from those files during recovery (in the simplified model), but may increase memory pressure because such pages cannot be flushed before commit.

---

## 2. Force vs. No-Force

* **Force Policy:** Requires all pages modified by a transaction to be flushed to disk before the transaction is considered committed. Since committed changes are already persisted in the main database files, **Redo** is generally unnecessary in the simplified recovery model. However, flushing multiple pages during every commit can increase commit latency.
* **No-Force Policy:** Allows a transaction to commit without flushing all its modified pages to disk. The commit can be acknowledged after the required log records are made durable, while modified data pages may remain in the buffer pool. If a crash occurs before those pages are written, committed changes must be reapplied using **Redo**.

---

## 3. Recovery Implications

| Policy | Recovery Implication | Reason |
| :--- | :--- | :--- |
| **Steal** | Undo required | Uncommitted changes may have been flushed to disk. |
| **No-Steal** | Undo generally unnecessary | Uncommitted changes aren't flushed to main DB files. |
| **Force** | Redo generally unnecessary | Committed pages are flushed before commit. |
| **No-Force** | Redo required | Committed changes may not yet be on disk. |

> **Note:** These are simplified recovery implications, not universal implementation guarantees.

---

## 4. Common Combination: Steal + No-Force

Many database recovery designs use the **Steal + No-Force** approach:
* **Steal** allows dirty pages to be flushed before a transaction commits. Therefore, recovery must be able to **undo** changes belonging to uncommitted transactions.
* **No-Force** allows transactions to commit without flushing all modified data pages. Therefore, recovery must be able to **redo** committed changes that were not yet persisted to the data files.

Consequently, this combination requires both **Undo** and **Redo**, typically supported through **Write-Ahead Logging (WAL)**.

### Remember:
* **Steal** $\rightarrow$ **Undo**
* **No-Force** $\rightarrow$ **Redo**
* **Steal + No-Force** $\rightarrow$ **Undo + Redo**