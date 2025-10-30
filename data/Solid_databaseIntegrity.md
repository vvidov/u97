[📋 Table of Contents](../toc.md)

---

# Database Integrity on solidDB

Referential integrity is handled by Uniface. 

## Locking

All Uniface locking types are supported. 

The default locking type is cautious. You can override cautious locking for individual entities by specifying optimistic locking in the entity's Locking property. 

You can specify paranoid locking by using the read/lock Proc instruction in the Read trigger of an entity. 

The SOL connector supports the U_VERSION mechanism to improve locking performance. It is strongly recommended that you use U_VERSION because this significantly reduces the chance of lock conflicts. 

## Commit/Rollback

Both the commit and rollback statements are fully supported by solidDB. There are no special considerations. 

Two-phase commit is not supported. 

## Transaction Control

Transactions are started implicitly by solidDB when required. 

**Related Information**  

[U_VERSION for Improving Locking Performance](Improving_locking_performance_with_U_VERSION.md "Uniface supports a version mechanism which can improve performance by using a field called U_VERSION. U_VERSION is a one-byte field which you must assign to an entity for it to work. In other words, it is not automatically available.")

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")

[Locking Strategies](Locking_strategies.md "Locking means protecting one or more rows from being overwritten by other users while you are working with those rows. Working with rows can be defined as either the simple act of reading those rows from the database, or the act of modifying those rows after retrieving them and before storing, or the act of storing those modified rows. The state that initiates locking depends on the type of locking which has been applied or defined.")

Transaction Control

[read](read_1.md "Fetch an occurrence of the hitlist.")

[commit](commit.md "Commit a transaction to a DBMS or path.")

[rollback](rollback.md "Undo the transaction \(if supported by DBMS\).")