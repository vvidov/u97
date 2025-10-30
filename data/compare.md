[📋 Table of Contents](../toc.md)

---

# compare

Compare fields of two adjacent occurrences. 

compare{/previous | /next} (FieldList) {from Entity} 

## Switches and Clauses

  * /previouscompare the fields of the active occurrence with those of the previous occurrence. 

  * /nextcompares the fields in the active occurrence with those of the next occurrence. This is the default behavior of compare. However, it is recommended that you use the /next switch for clarity. 

  * fromspecifies an entity containing the fields to compare. If omitted, the active occurrence of the current entity (available in $entname) is used. 

## Parameters

  * FieldListlist of field names. The FieldList is of the form: 

LitFieldName 1 , LitFieldName 2 , ... LitFieldName n . 

  * LitFieldNameliteral name of a field in the entity being compared. Do not enclose the name in double quotation marks (") or qualify the name with the entity and application model name. If FieldList contains only one LitFieldName, the surrounding parentheses (()) are not required.

  * Entitystring, or field, variable, function, or parameter that evaluates to a string that contains the name of an entity. For example:

    * String: "INVOICES". 

    * Field: FIELD1, where FIELD1 contains "INVOICES"

    * Variable: $1, where $1 contains "INVOICES"

    * Function: $entname, where $entname contains "INVOICES"

    * Parameter: PARAM1, where PARAM1 contains "INVOICES"

## Return Values

The compare statement sets both $status and [$result](result.md "Return the result of certain Proc statements and tree widget events."). 

Table 1. Values returned in $statusValue | Description  
---|---  
-1 | An error occurred. $procerror contains the exact error. In this situation, $result is always 0.   
0 | No error occurred. This can be returned even when there is no next or previous occurrence.   
  
Table 2. Values returned by compare in $result Value  |  Meaning   
---|---  
1  |  Perfect match of all specified fields.   
0  |  Fields do not match. (This value is also returned if $status is -1.)   
-1  |  No previous or next occurrence.   
  
Table 3. Values commonly returned by $procerror following compare Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> ()  |  Errors during network I/O.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in all Uniface component types.

## Description

The compare statement compares the contents of fields listed in FieldList with the corresponding fields in the next or previous occurrence. The compare statement first formats the data in the listed fields before comparing them. This allows the assignment to be done in Proc code without a compare error occurring. 

The following example shows the use of the compare statement: 

    ; trigger: Leave Printed Occurrence
    
    compare/next (INVDATE) from "INVOICE"
    if ($result <= 0)
       printbreak "SUBTOTAL"
       if ($result = 0)
          eject
          printbreak "TITLE"
       endif
    endif

**Related Information**  

printbreak

[$next](next.md "Return the value of the next occurrence of a field.")

[$previous](previous.md "Return the value of the field in the previous occurrence.")