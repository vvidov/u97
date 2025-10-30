[📋 Table of Contents](../toc.md)

---

# Transaction Control on Informix

If there is no transaction logging, the commit and rollback instructions are ignored. When there is transaction logging, both of these instructions are supported by Informix. 

Never use commit and rollback in an SQL string with the sql Proc statement when you are using the single connection mechanism. If you end a transaction on a logon path, that transaction ends on all paths accessed by the connector. 

Multiple concurrent transactions are supported with the multiple connection mechanism, in which each connection has its own transaction. Global transactions, in which a single transaction spans databases over multiple connections, are not supported by Informix. 

## Two-Phase Commit

This is supported transparently by Informix. 

**Related Information**  

Transaction Control

Database Access on Informix