[📋 Table of Contents](../toc.md)

---

# W

Set the maximum number of seconds the connector waits for a lock. 

USYS$INS_PARAMS WN

## Arguments

Nmaximum number of seconds that the connector waits for a lock; value can be 0 (wait indefinitely) or a positive integer

## Use

Do not use this connector option if the U4.0 connector is configured and a TM is running. You should use Ingres environment variables (such as ING_SYSTEM_SET, ING_SET_DBNAME, and ING_SET) to specify locking parameters. For information on these environment variables, see your Ingres documentation. 

## Description

This connector option lets you specify how long the connector should wait for a lock to be released. 

Setting N to 0 (zero) causes Ingres to wait until the lock is released, which can be an infinite amount of time. Only set N to 0 in environments where transactions are less than a few seconds, because you will not be informed that the occurrence that you are trying to lock is already locked by another user. 

If you attempt to read an occurrence that is already locked by another user and N is set to a positive integer, Uniface displays a message informing you that the occurrence is locked after N sceonds have elapsed.

![Note icon](../images/note_icon.gif)Note:  Prior to INS U3.0, this option had to be set to 0 to enable the stepped hitlist mechanism. For INS U3.0 and higher, this is no longer the case. You can now use the stepped hitlist mechanism and set this parameter to a value greater than 0.