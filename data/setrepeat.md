[📋 Table of Contents](../toc.md)

---

# setRepeat()

Set the repeat count for the UTIMER component. 

operation setRepeat  
params  
      numeric Count : IN  
endparams

## Parameters

Countinteger that specifies how many times the current instance of the UTIMER component will send its message. 0 indicates unlimited repetition. The default is 1. 

## Return Values

The value returned in $status is always 0. 

## Use

Allowed in all Uniface component types. 

## Description

The setRepeat() operation sets the repeat count for the current instance of the UTIMER component.