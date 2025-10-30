[📋 Table of Contents](../toc.md)

---

# $atan

Return the arc tangent of X. 

$atan(X)

## Parameters

Xnumeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. 

## Return Values

Calculated arc tangent value. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in form, service, session service, entity service, and report components. 

## Description

The $atan function calculates the arc tangent of X, that is, it returns that angle, in radians, whose tangent ($tan) is X. 

The following example returns the arc tangent of the given expression: 

    $ARCTAN$ = $atan(1 / 2)

**Related Information**  

$tan