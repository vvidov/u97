[📋 Table of Contents](../toc.md)

---

# lock

Set error to 100 when an error occurs on the read/lock.

USYS$INF_PARAMS lock

## Description

The lock option will return a lock error of 100 instead of the default 25. This option is implemented to allow behavior previously available with the Informix connector.

If this option is not present, the error returned is 25.