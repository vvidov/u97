[📋 Table of Contents](../toc.md)

---

# $frac

Return the fractional part of X. 

$frac(X)

## Parameters

Xa numeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. 

## Return Values

Fractional part of X. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in all Uniface component types.

The following example returns the fractional part of the given expression: 

    $fracOf$ = $frac(ANUMBER / 100)

If the value of ANUMBER is 234, the result stored in $fracOf$ is 0.34. 

**Related Information**  

$int