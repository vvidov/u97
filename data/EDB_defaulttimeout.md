[📋 Table of Contents](../toc.md)

---

# defaulttimeout

Number of milliseconds a transaction waits for another transaction to release a lock.

USYS$EDB_PARAMS defaulttimeout = Milliseconds

## Arguments

Default value is 2000.

## Description

If the timeout time elapses, the transaction fails. 

If your application requires data to be flushed immediately, you should set defaulttimeout to a low value. 

Flushing is a resource-intensive operation and may affect performance.