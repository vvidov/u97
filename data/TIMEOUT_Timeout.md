[📋 Table of Contents](../toc.md)

---

# Timeout

Indicates whether a timeout applies to the client response.

Attribute | Value  
---|---  
Physical Property Name| TIMEOUT  
Property Type| boolean  
  
## Description

A timeout occurs if a client does not receive a response to a request within the timeout period. By default, there is no timeout. 

## Tuxedo

By default, the Timeout property is cleared, so the Tuxedo tpcall flag TPNOTIME is turned on and the call will never time-out. 

Selecting the Timeout property turns the TPNOTIME flag off.