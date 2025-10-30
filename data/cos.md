[📋 Table of Contents](../toc.md)

---

# $cos

Return the cosine of X. 

$cos(X)

## Parameters

X angle in radians or a field (or indirect reference to a field), a variable, or a function or expression which evaluates to an angle in radians. 

## Return Values

Calculated cosine _X_. 

If an error occurs, $procerror contains a negative value that identifies the exact error. 

## Use

Allowed in form, service, session service, entity service, and report components. 

The following example returns the cosine of the given expression: 

    $COSINEPIR$ = $cos($pi() * RADIANS)

**Related Information**  

[$acos](acos.md "Return the arc cosine of X.")