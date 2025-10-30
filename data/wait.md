[📋 Table of Contents](../toc.md)

---

# wait

Wait for a lock to succeed. 

USYS$RDB_PARAMS = wait

USYS$RDB_PARAMS = W

## Use

The no wait (N), wait (W), and delay (D) connector options are mutually exclusive. 

## Description

N or no wait is the default setting. This means that if you try to lock a record for write access and that record is already locked for write access by another user, your process does not wait for the lock to be allowed. A lock failure is returned immediately. 

The W or wait connector option causes Rdb to wait for the lock to succeed. 

If you want to wait a limited time for a lock to succeed, specify the D connector option followed by a space and the number of seconds. If seconds is smaller than one or bigger than 65535 an error will occur. 

**Related Information**  

[delay](delay.md "Wait seconds for lock to succeed.")

[no wait](no_wait.md "Do not wait for lock to succeed \(default\).")