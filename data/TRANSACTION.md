[📋 Table of Contents](../toc.md)

---

# transaction

A complete, logical unit of work, such as adding, deleting, or updating one or more records in one or more databases.

In Uniface, a transaction is the processing that occurs between two commit Proc instructions, or between the start of an application and the first commit. A transaction can be rolled back with the rollback Proc instruction if an error occurs. DBMSs that do not support an equivalent instruction cannot implement transaction control (instead, commit and rollback cause the DBMS to release all locks, if not already released).