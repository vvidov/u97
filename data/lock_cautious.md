[📋 Table of Contents](../toc.md)

---

# lock cautious

Use cautious locking. 

USYS$RDB_PARAMS = lock cautious

USYS$RDB_PARAMS = C

## Use

The lock optimistic (O), lock cautions (C), and read write (A) connector options are mutually exclusive. 

## Description

By default this connector uses optimistic locking. The C or lock cautious connector option sets the connector to cautious locking. For more information, see Uniface I/O Behavior.. 

Although optimistic locking is the default, the O or lock optimistic connector option is provided so that you can set the overall locking strategy to cautious. You can override this locally using the O connector option when necessary. 

The connector option A or read write can also be regarded as a locking connector option (Rdb-style locking). 

**Related Information**  

lock optimistic

read write