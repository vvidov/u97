[📋 Table of Contents](../toc.md)

---

# Commit/Rollback Support on Rdb

Both the commit and rollback Proc statements are supported by Rdb. The commit statement commits the transaction on the connection of the specified path. If there are multiple paths associated with the connection, they are all committed. The rollback statement rolls back the transaction in the same manner. 

## Two-Phase Commit

Two-phase commit is not supported. 

## Commit and Cursors

In Rdb, updated values of a record cannot be seen by another transaction until the update has been committed. By default, a commit in Rdb also closes the open cursors. For example, the commit on form B closes the cursor. As a result the hitlist on form A is no longer available.

    Form A: retrieve, update (no commit)
    activate Form B
    Form B: retrieve, update, commit

When scrolling this results in the following error: 

    Exception RDB7041 driver (12):Close of table/list failed.
    Exception Rdb Version 7.0 (24000):%SQL-F-CURNOTOPE, Cursor C31704944_1 is notopened.

## Holding Cursors

The hold cursors setting holds the cursors open after a commit. This setting is not supported by Uniface. It is recommended that you not use this setting, as it uses extra resources and can degrade performance of the DBMS. 

Instead, use and SQL statement to keep the cursors open. To force Rdb to keep the cursors open use the following SQL statement: 

    sql "set hold cursors on commit"

**Related Information**  

Transaction Control