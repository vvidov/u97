[📋 Table of Contents](../toc.md)

---

# $asin

Return the arc sine of X. 

$asin(X)

## Parameters

Xnumeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. X must be in the range -1 through 1, inclusive. 

## Return Values

Calculated arc sine value. 

If an error occurs, $procerror contains a negative value that identifies the exact error.

Table 1. Values of $procerror Commonly Returned Following $asinValue  |  Error constant  |  Meaning   
---|---|---  
-1203  |  <UPROCERR_RANGE> |  Value out of range.   
  
## Use

Allowed in form, service, session service, entity service and report components. 

## Description

The function $asin calculates the arc sine of X, that is, it returns that angle, in radians, whose sine ($sin) is X. 

The following example returns the arc sine of the given expression: 

    $ARCSIN$ = $asin(1 / 2)

**Related Information**  

$sin