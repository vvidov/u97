[📋 Table of Contents](../toc.md)

---

# $dberror

Return the error code reported by the DBMS. 

$dberror

## Return Values

Error number that was set when the DBMS or network driver encountered an error situation. The value is given by the DBMS or network to the driver, so it is DBMS- or network-specific. For more information, consult the documentation for your DBMS or network. 

## Use

Allowed in all components. 

## Description

The error number returned by the DBMS is not the same as the error code returned to Uniface by the DBMS driver. Your driver can use $dberror to return internal driver errors as well as DBMS errors. 

To retrieve the associated error message, use $dberrortext.

The following example puts the value of $dberror into the message frame if an error occurs ($status is negative): 

    if ($status < 0)
       putmess "DBMS / Network error %%$dberror: %%$dberrortext"
    endif

**Related Information**  

$error

[$dberrortext](dberrortext.md "Return the text of an error reported by the DBMS.")