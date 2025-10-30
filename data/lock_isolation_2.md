[📋 Table of Contents](../toc.md)

---

# lock isolation

Set the isolation level of transactions.

USYS$MQL_PARAMS = lock isolation: repeatable read | read committed | read uncommitted | serializable

USYS$MQL_PARAMS = lock isolation: rr | rc | ru | sl 

## Description

This option specifies the isolation level for the database transactions of the connector. If not specified, the default is read committed. 

This option is applicable for MySQL 4.1 and up.