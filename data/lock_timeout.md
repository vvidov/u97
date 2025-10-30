[📋 Table of Contents](../toc.md)

---

# lock timeout

Set a time-out period for transaction and query requests. 

USYS$Mnemonic_PARAMS = lock timeout : Seconds | infinite

USYS$Mnemonic_PARAMS = locktime: Seconds | infinite

## Arguments

Secondsmaximum number of seconds to wait for a query to return results or a transaction to successfully complete; if not specified, the default is 10 seconds

## Use

Applies to |  Mnemonic |  Connector Syntax  
---|---|---  
MS SQL connector |  MSS |  USYS$MSS_PARAMS  
SAP HANA connector |  HAN |  USYS$HAN_PARAM  
  
## Description

![Note icon](../images/note_icon.gif)Note: To specify the maximum time to wait for a lock, use the maxlockwait option.