[📋 Table of Contents](../toc.md)

---

# numgen

Increment the value of the specified counter. 

numgen CounterName, Increment{, LibName} 

## Parameters

  * CounterNamestring that contains the name of a counter in LibName, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * Incrementconstant, field, or variable that evaluates to an integer value from -2,147,483,648 through 2,147,483,647. 

  * LibNamestring containing the name of the library to which CounterName belongs, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

## Return Values

Table 1. Values returned by numgen in $status  Value  |  Meaning   
---|---  
0  |  Counter was successfully incremented; $result contains the new number.   
-1  |  The value of the counter went out of range, CounterName not defined, or Uniface was unable to access UOBJ.TEXT.   
-2  |  Increment was out of range.   
  
Table 2. Values commonly returned by $procerror following numgen Value  |  Error constant  |  Meaning   
---|---|---  
 |  <UIOSERR_*> (-2 through -12)  |  Errors during database I/O.   
 |  <UNETERR_*> (-16 through -30)  |  Errors during network I/O.   
-1108  |  <UPROCERR_COUNTER> |  Uniface was unable to access UOBJ.TEXT or the counter is not defined.   
-1203  |  <UPROCERR_RANGE> |  Value out of range. The value of the increment or the generated counter is incorrect.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The numgen statement generates a unique number for a counter. This statement finds the current value of Counter, increases it by Increment, and returns the resulting value in $result. 

Both the argument Increment and the value generated for CounterName must be in the range -2,147,483,648 through 2,147,483,647, inclusive (that is, -2 31  through 2 31 -1). 

If LibName is omitted, the library SYSTEM_LIBRARY is used. Libraries allow different projects to maintain their own set of counters. (The current library is available in $variation.) 

## Using Counters

Counters are global objects stored in UOBJ.TEXT, which is accessed via the path $UUU. Since several users can update a counter at the same time, locking problems can easily occur with UOBJ.TEXT occurrences if users wait a long time between store actions. 

To avoid locking problems, it is a good idea to follow a numgen (or numset) statement with a commit "$UUU" statement, if your DBMS supports this feature. If your DBMS does not support commit and rollback actions, the new number is stored immediately. 

(For consistency reasons, Uniface does not automatically commit your counter. If there is a store error and the new number has not yet been committed, that number is available for reuse after the rollback, which would not be possible if you had immediately committed $UUU.) 

## Example: Generate Unique Sequence Numbers 

The following example uses the numgen statement to generate unique sequence numbers for a record: 

     ; trigger: Execute
    
    numgen "INVOICE_NUMBER", 1, "COUNTER_LIB"
    if ($status < 0)
       message "Error generating sequence number."
       rollback "$UUU"
       edit SEQNO
       done
    else
       SEQNO = $result
       commit "$UUU"
       edit NAME
    endif

## Example: Generate an Invoice Number 

The following example generates a new invoice number using numgen in the Add/Insert Occurrence trigger. Placing the code in this trigger can result in the sequence numbers being lost if the user does not store the data. 

     ; trigger: Add/Insert Occurrence
    ; Add occurrence
    ; Insert occurrence
    ; generate new invoice number
    ; set new invoice number
    
    if ($rettype = 65)
       creocc "INVOICE", $curocc + 1
    else
       creocc "INVOICE", $curocc
    endif
    
    numgen "INV_COUNT", 1, $variation
    INV_NUM/init = $result
    commit "$UUU"

**Related Information**  

[$result](result.md "Return the result of certain Proc statements and tree widget events.")

numset

[$variation](variation.md "Return or set the name of the library to use for the application or component.")