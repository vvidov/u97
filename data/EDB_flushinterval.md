[📋 Table of Contents](../toc.md)

---

# flushinterval

Specifies the interval (in seconds) in which the dirty pages in a volume are flushed to disk.

USYS$EDB_PARAMS flushinterval=Seconds

## Arguments

Secondsinteger from 1 to 1000; default is 10 seconds

## Description

The flushinterval determines how often EDB writes changes to disk. The shorter the flush interval, the more often EDB writes to disk. 

If the application crashes before changes have been flushed, the changes are lost.