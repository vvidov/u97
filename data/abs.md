[📋 Table of Contents](../toc.md)

---

# $abs

Return the absolute value of X (|X|). 

$abs(X)

## Parameters

Xnumeric constant, or a field (or indirect reference to a field), variable, function, or expression that evaluates to a numeric value. 

## Return Values

Absolute value of X. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in all Uniface component types.

The following example returns the absolute value of the given expression: 

    $ABSOF$ = $abs(ANUMBER - 100)

If the value of ANUMBER is 25, the value stored in $ABSOF$ is 75.