[📋 Table of Contents](../toc.md)

---

# open cursors

Specify the allowed number of open cursors.

USYS$RDB_PARAMS = open cursors Number

USYS$RDB_PARAMS = U Number

## Arguments

Numberallowed number of open cursors; if less than 4, the connector uses the value as the minimum number; otherwsie the number is considered to be the maximum

## Description

Rdb does not place any restriction on the number of cached statements and open cursors in the database. In practice, however, these numbers are limited by the amount of workspace granted to your process by the system. 

If there is no workspace left at a certain point, Rdb is not able to inform the connector of this situation. Instead, Rdb attempts to allocate the resources your process needs. This is expensive in terms of performance, and can slow your system down considerably. 

Using the cache size and open cursors connector options, you can specify your preferred limits. The connector makes sure that the number of cached statements in the database are kept below the number you specified with the S or cache size connector option. Uniface makes sure that there are never more cursors open than the number you specified with the U or open cursors connector option. 

When you specify a number of cached statements below six or a number of open cursors below four, the connector uses these minimal values instead, for performance reasons. 

**Related Information**  

[cache size](cache_size.md "Specify the allowed number of cached statements.")