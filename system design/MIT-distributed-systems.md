### session 4 notes:
# Lecture 4: Primary-Backup Replication

## Key Concepts

- **Replication:** Maintaining multiple copies of a service to improve availability and fault tolerance.
- **Primary:** The replica that handles client requests.
- **Backup:** A replica that maintains synchronized state and can take over after a primary failure.
- **Fail-stop failure:** A failure in which a server stops executing operations.
- **State Transfer:** The primary transfers its updated state to backup replicas.
- **Replicated State Machine (RSM):** Replicas execute the same operations in the same order to maintain identical states.
- **Deterministic Execution:** Identical initial states and ordered inputs must produce identical results.
- **Non-deterministic Events:** Events such as network inputs, interrupts, and timing-related operations that can cause replicas to diverge.
- **Logging Channel:** Transfers execution-related events from the primary to the backup.
- **Output Rule:** The primary must not expose an output before the backup has received the necessary information to reproduce it.
- **Failover:** Transferring service responsibility from a failed primary to its backup.
- **Split Brain:** A situation where multiple replicas incorrectly believe they are the active primary.
- **Test-and-Set:** An atomic operation used by an external arbitrator to prevent multiple replicas from becoming primary.

## Main Takeaways

1. Replication improves availability but does not automatically protect against software bugs.
2. State transfer can be expensive when the system state is large.
3. Replicated State Machines can reduce network traffic by replicating operations instead of the entire state.
4. Deterministic execution is essential for keeping replicas consistent.
5. Non-deterministic events must be coordinated across replicas.
6. Output rules help prevent inconsistent externally visible results during failover.
7. Split-brain prevention requires a reliable mechanism to ensure that only one replica acts as primary.

---
---

### Fault Tolerance vs. Application Correctness

VMware FT provides fault tolerance at the machine level, but it does not guarantee application correctness.

If an application contains a logical bug (e.g., calculating an incorrect order price), VMware FT will replicate the same incorrect execution on the backup VM.

**Key takeaway:**
- Fault Tolerance protects against machine failures.
- It does not protect against application-level logical bugs.
- Replication does not automatically make an application correct; it only keeps replicas synchronized.

---
---


