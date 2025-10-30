[📋 Table of Contents](../toc.md)

---

# scope transaction

Use DBKEY SCOPE IS TRANSACTION when connecting.

USYS$RDB_PARAMS = scope transaction

## Description

Use this option to specify that the connector should use DBKEY SCOPE IS TRANSACTION rather than DBKEY SCOPE IS ATTACH when connecting to the database.

When you use this parameter, RDB will hold locks on deleted rows only for the duration of the transaction. In contrast, DBKEY SCOPE IS ATTACH will keep these locks during the lifetime of the application, thus preventing the space of deleted rows to be used by other applications. Choosing between SCOPE IS ATTACH (which is the default for reasons of backward compatibility) and SCOPE IS TRANSACTION (which is the mode recommended by Oracle) is a trade-off between performance and concurrency, and should be considered very carefully. Please consult your Oracle Rdb documentation for more information on DBKEY SCOPE.