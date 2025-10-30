[📋 Table of Contents](../toc.md)

---

# Referential Integrity Management on ODBC

Referential integrity is handled by Uniface. 

## Commit and Rollback

The commit and rollback statements are supported provided the chosen DBMS supports these statements. 

Two-phase commit is not supported. 

## Locking

All Uniface locking types are supported if the DBMS supports them. 

The default locking type is optimistic. You can specify the locking type for tables that share the same ODBC Connector (for example OD1) by using the [default locking](default_locking.md "Set the default locking strategy employed by Uniface.") connector option. However, if the locking type is specified in Uniface Application Model, it overrides any locking type specified using the default locking option. 

## read/lock 

You can specify paranoid locking by using the read/lock Proc instruction in the Read trigger of an entity. 

## U_VERSION

The ODBC Connector supports the U_VERSION mechanism to improve locking performance. It is strongly recommended that you use U_VERSION because this significantly reduces the chance of lock conflicts. 

**Related Information**  

[U_VERSION for Improving Locking Performance](Improving_locking_performance_with_U_VERSION.md "Uniface supports a version mechanism which can improve performance by using a field called U_VERSION. U_VERSION is a one-byte field which you must assign to an entity for it to work. In other words, it is not automatically available.")