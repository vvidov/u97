[📋 Table of Contents](../toc.md)

---

# $tan

Return the tangent of X. 

$tan (X)

## Parameters

Xangle in radians or a field (or indirect reference to a field), a variable, or a function or expression which evaluates to an angle in radians. 

## Return Values

Tangent of X

If an error occurs , $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $tanValue  |  Error constant  |  Meaning   
---|---|---  
-1208  |  <UPROCERR_OVERFLOW> |  Overflow.   
  
## Use

Allowed in all Uniface component types.

The following example returns the tangent of the given expression: 

    $tanPiR$ = $tan($pi() * RADIANS)

**Related Information**  

[$atan](atan.md "Return the arc tangent of X.")