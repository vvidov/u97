[📋 Table of Contents](../toc.md)

---

# lock level

Set the Sybase transaction isolation level. 

SYS$SYB_PARAMS = lock level 0 | 1 | 3

## Arguments

  * 0dirty reads. These do not acquire any locks, and are not recommended. With this level, it is possible that the result set of a level 0 scan changes while the scan is in progress. 

  * 1allows shared read locks on data. This is the standard Sybase lock level. (Default) 

  * 3the Sybase SQL Server applies a holdlock to all select and readtext operations in a transaction until the end of that transaction. This lock isolation level can cause problems in a multiuser environment, because locks are held longer than normally.