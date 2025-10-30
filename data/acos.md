[📋 Table of Contents](../toc.md)

---

# $acos

Return the arc cosine of X. 

$acos(X)

## Parameters

Xnumeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. X must be in the range -1 through 1, inclusive. 

## Return Values

Calculated arc cosine value. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $acosValue  |  Error constant  |  Meaning   
---|---|---  
-1203  |  <UPROCERR_RANGE> |  Value out of range.   
  
## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The $acos function calculates the arc cosine of X, that is, it returns that angle, in radians, whose cosine (see $cos) is X. 

The following example returns the arc cosine of the given expression: 

    $ARCOSIN$ = $acos(1 / 2)

**Related Information**  

$cos