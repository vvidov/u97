[📋 Table of Contents](../toc.md)

---

# Transaction Control on Ingres

Both the commit and rollback statements are supported by Ingres. However, you should not use these statements in SQL Editor. 

## Running with a Transaction Manager

If a transaction Manager is running, commits and rollbacks are managed by the TM. For commit and rollback statements, the statements are passed to the TM, instead of the INS connector. 

## Two-Phase Commit

Two-phase commit is supported on Ingres. Activate this for your Uniface application by setting the $TWO_PHASE_COMMIT assignment in the application assignment file. 

When two-phase commit is activated, Uniface coordinates the distributed transaction by maintaining a file called INShigh_transaction_id.dxs in the current directory. Uniface records the transaction state of each session in this file. The possible transaction states are: 

  * Session uncommitted, transaction in progress. 

  * Session prepared to commit (phase 1 of the commit process). 

  * Session committed (phase 2 of the commit process). 

  * Session closed, you are now logged off. 

**Related Information**  

Transaction Control