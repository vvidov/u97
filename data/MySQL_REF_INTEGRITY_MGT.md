[📋 Table of Contents](../toc.md)

---

# Referential Integrity Management on MySQL

Referential integrity is handled by Uniface. 

## Commit and Rollback

The commit and rollback instructions are fully supported by MySQL Server, provided you use the correct storage engine. 

Two-phase commit is not supported. 

## Locking

All Uniface locking types are supported. 

The default locking type is cautious. You can override cautious locking for individual entities by specifying optimistic locking in the entity definition in the application model.

## read/lock 

You can specify paranoid locking by using the read/lock Proc instruction in the Read trigger of an entity. 

## U_VERSION

The MySQL connector supports the U_VERSION mechanism to improve locking performance. It is strongly recommended that you use U_VERSION, because this significantly reduces the chance of lock conflicts. 

## Transactions

Transactions are started implicitly by MySQL when required. 

**Related Information**  

Transaction Control

[U_VERSION for Improving Locking Performance](Improving_locking_performance_with_U_VERSION.md "Uniface supports a version mechanism which can improve performance by using a field called U_VERSION. U_VERSION is a one-byte field which you must assign to an entity for it to work. In other words, it is not automatically available.")