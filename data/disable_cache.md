[📋 Table of Contents](../toc.md)

---

# disable cache

Keeps only the most recent statement in cache.

USYS$ORA_PARAMS = disable cache

## Use

Use this setting only for analysis and testing, for example, to ensure that the cache is not returning the wrong statement.

![Caution icon](../images/caution_icon.jpg)Caution:

Using this option can significantly degrade performance. It is recommended that it not be used in a production environment.

## Description

The Oracle connector cache ensures that a statement put into the cache is prepared and bound, and that a cursor is opened. 

Setting the disable cache option ensures that only most recent statement put into the cache is held there. Caching a second statement causes the first to be removed from the cache, so the next time it is required, the statement must be prepared and bound again. This can negatively affect performance.