[📋 Table of Contents](../toc.md)

---

# Rdb Migration/Conversion Support

A number of connector options with their short format were already present in the U2.x connectors. The meaning of these connector options (N, W, D, O, C, A, S, U, and E) has not changed. However, they must now conform to new syntax rules. 

For example, the old assignment: 

    USYS$RDB_PARAMS = D4EOS8

must now be specified as: 

    USYS$RDB_PARAMS = D 4, E, O, S 8

You may also use the new long format: 

    USYS$RDB_PARAMS = delay 4, defer, lock optimistic, cache size 8

**Subtopics**

  * Upgrade from the Rdb U2.x to the Rdb U4.1 Connector