[📋 Table of Contents](../toc.md)

---

# $sin

Return the sine of X. 

$sin(X)

## Parameters

Xangle in radians or a field (or indirect reference to a field), a variable, or a function or expression which evaluates to an angle in radians. 

## Return Values

Sine of X

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in all Uniface component types.

The following example returns the sine of the given expression: 

    $sinePiR$ = $sin($pi() * RADIANS)

**Related Information**  

[$asin](asin.md "Return the arc sine of X.")