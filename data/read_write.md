[📋 Table of Contents](../toc.md)

---

# read write

Always start READ WRITE transactions (Rdb-style locking). 

USYS$RDB_PARAMS = read write

USYS$RDB_PARAMS = A

## Use

The lock optimistic (O), lock cautions (C), and read write (A) connector options are mutually exclusive. 

## Description

By default, the connector starts a READ ONLY transaction on a single channel connection (for more information, see the section on Connections in chapter 5 Transaction control). The connector commits the READ ONLY transaction and starts a READ WRITE transaction only when the first database update is requested. For the connector to start a READ WRITE transaction and not READ ONLY, set the A or read write connector option in USYS$RDB_PARAMS. 

Reading records in a READ ONLY transaction causes Rdb to take a snapshot of the records. As long as your process does not start a new transaction using the same records, you can read the contents of these records many times. What is being read is the snapshot, and any other user can also read the same records. This is true even if someone else updates the same records in the meantime. 

If you read records in a READ WRITE transaction, Rdb places a write lock on the records, which makes it impossible for other users to read or update the records. (This is the reason that this connector option is a locking connector option: Rdb-style locking.) 

The Rdb documentation states that running without snapshots gives better performance, however, READ WRITE transactions significantly decrease concurrency. 

**Related Information**  

[lock optimistic](lock_optimistic.md "Use optimistic locking \(default\).")

[lock cautious](lock_cautious.md "Use cautious locking.")