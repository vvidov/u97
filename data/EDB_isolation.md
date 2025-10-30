[📋 Table of Contents](../toc.md)

---

# isolation

Specifies the isolation level in which the connector operates.

USYS$EDB_PARAMS isolation=readcommitted | repeatableread | serializable

## Arguments

  * readcommittedwrite locks are kept until the end of the transaction, but read locks are released as soon as the data is selected; lowest level of isolation.

  * repeatablereadread and write locks until the end of the transaction.

  * serializableread and write locks are released only at the end of the transaction, and transactions are executed serially; highest level of transaction isolation.

## Description

Depending on the isolation level, rows can be locked as soon as data is read, thus blocking other transactions from changing that row.