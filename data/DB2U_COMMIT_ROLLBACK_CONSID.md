[📋 Table of Contents](../toc.md)

---

# Commit/Rollback Support on DB2 

Both the commit and rollback instructions are supported by the DB2 connector. However, you should never use them in an SQL string with the sql instruction. 

## Two-Phase Commit

Not supported.

**Related Information**  

Transaction Control

[commit](commit.md "Commit a transaction to a DBMS or path.")

rollback

sql