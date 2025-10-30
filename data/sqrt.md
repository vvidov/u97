[📋 Table of Contents](../toc.md)

---

# $sqrt

Calculate the square root of X. 

$sqrt(X)

## Parameters

Xpositive numeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a positive numeric value. 

## Return Values

Square root of X

If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $sqrtValue  |  Error constant  |  Meaning   
---|---|---  
-1204  |  <UPROCERR_NEGATIVE> |  Negative value not allowed.   
  
## Use

Allowed in all Uniface component types.

The following example computes the square root of 0.5. 

    $root$ = $sqrt(1 / 2)