[📋 Table of Contents](../toc.md)

---

# $fact

Calculate the factorial of X (X!). 

$fact(X)

## Parameters

Xpositive integer constant, or a field (or indirect reference to a field), a variable, or a function or expression that can be converted to a positive, whole (integer) number. 

The result of $fact must be less than 1 * 10 9999 , which means that X must be positive and less than 3249. 

## Return Values

Calculated factorial of X. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $factValue  |  Error constant  |  Meaning   
---|---|---  
-1204  |  <UPROCERR_NEGATIVE> |  Negative value not allowed.   
-1206  |  <UPROCERR_INTEGER> |  Not an integer.   
-1208  |  <UPROCERR_OVERFLOW> |  Overflow.   
  
## Use

Allowed in all Uniface component types.

The following example returns the factorial of 13: 

    $FACTOR$ = $fact(13)