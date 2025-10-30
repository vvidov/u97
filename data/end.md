[📋 Table of Contents](../toc.md)

---

# end

Marks the end of a Proc module, operation, or trigger. 

end

## Return Values

The end statement does not affect the value of $status. 

## Use

Allowed in all Uniface component types.

## Description

The end statement indicates the end of a Proc module or operation. If this statement is encountered during execution, an implicit done is executed and the module or operation ends, returning the current value of $status. If an entry or operation statement or the end of the trigger is encountered, an end (and implicit done) for the previous Proc module or operation is assumed. 

Proc statements after an end are not recognized unless they are part of another Proc module or operation. That is, if Proc statements following an end are meant to be executed, the statement immediately following the end should be an entry or operation statement. 

Labels defined with blockdata statements must be defined at the end of a Proc module or operation, before the end statement is encountered. 

The following example shows the use of end for a trigger and an entry statement: 

    trigger _store 
    call LSTORE
    end ; end trigger

    ; container: Local Proc Modules (component-level)
    
    entry LSTORE
       store
       if ($status < 0)
          message "Store error!"
          rollback
       else
          message "Store done."
          commit
       endif
    end ; end LSTORE entry

## Example: Defining an Operation

The following example shows the operation DISCOUNT, defined in the Operations trigger of a service component named SERV1: 

     ; Operations trigger of service SERV1
    operation DISCOUNT
    params
       string CUSTID : IN
       numeric AMOUNT : INOUT
       numeric PERCENTAGE : OUT
    endparams
    ; no discount till proven otherwise
    ; 20% discount for Uniface
    ; 15% discount for Acme
    ; adjust amount
    PERCENTAGE = 0
    if ( CUSTID == "ufbv" ) PERCENTAGE = 20
    if ( CUSTID == "acme" ) PERCENTAGE = 15
    AMOUNT = AMOUNT * ( 100 - PERCENTAGE) / 100
    end

The operation DISCOUNT could be referenced from another component as follows: 

     activate "SERV1".DISCOUNT (ID.CUST, TOTAL.INVOICE, $DISCOUNT$)

**Related Information**  

entry

operation