[📋 Table of Contents](../toc.md)

---

# getRepeat()

Get the repeat count from the UTIMER component. 

operation getRepeat  
params  
      numeric Count : OUT  
endparams

## Parameters

Countinteger that indicates how many times the current instance of the UTIMER component sends its message. A Count of 0 indicates unlimited repetition. 

## Return Values

The value returned in $status is always 0. 

## Use

Allowed in all Uniface component types. 

## Description

The getRepeat() operation gets the repeat count for the current instance of the UTIMER component.