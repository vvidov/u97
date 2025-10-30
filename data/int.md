[📋 Table of Contents](../toc.md)

---

# $int

Return the integer part of X. 

$int(X)

## Parameters

Xnumeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. 

## Return Values

Calculated value. 

## Use

Allowed in all Uniface component types.

The following example returns the integer part of the given expression: 

    $intpart$ = $int(ANUMBER / 1000)

If the value of ANUMBER is 3456, the value stored in $intpart$ is 3. 

**Related Information**  

[$frac](frac.md "Return the fractional part of X.")