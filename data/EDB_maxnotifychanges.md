[📋 Table of Contents](../toc.md)

---

# maxnotifychanges

Specifies the maximum number of changes to queue during a transaction.

USYS$EDB_PARAMS maxnotifychanges = NumberOfChanges

## Arguments

NumberOfChangesmaximum number of changes to queue during a transaction; default value is 1000.

## Description

Use this setting to improve performance during long-running transactions. When the maxnotifychanges threshold is exceeded, notification clients do not receive insert, update, and delete notifications. Instead, they receive only volume changed notifications.

For more information, see the EDB documentation.