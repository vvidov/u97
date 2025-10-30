[📋 Table of Contents](../toc.md)

---

# Transaction Control on Microsoft SQL Server

## Commit and Rollback

Both the commit and rollback instructions are fully supported by Microsoft SQL Server. 

Two-phase commit is not supported. 

## Starting Point of a Transaction

Transactions are started by the ODBC connector manager when required. 

## Implicit Rollbacks

If an update or a delete causes a trigger to rollback the transaction, no work is allowed on the logon path until the kernel issues a request to end the transaction. This prevents users from performing work that they believe is inside the transaction that has been rolled back. 

![Note icon](../images/note_icon.gif)Note:  Users should not modify the MS-SQL triggers created by Uniface. 

**Related Information**  

Transaction Control