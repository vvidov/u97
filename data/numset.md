[📋 Table of Contents](../toc.md)

---

# numset

Initialize the value of the specified counter. 

numset CounterName, InitialValue{, LibName} 

## Parameters

  * CounterNamestring containing the name of a counter in LibName, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * InitialValueconstant, field, or variable that evaluates to an integer value. The integer must be in the range -2,147,483,648 through 2,147,483,647, inclusive (that is, -2 31  through 2 31 -1). 

  * LibNamestring containing the name of the library to which CounterName belongs, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If LibName is omitted, the library SYSTEM_LIBRARY is used. Libraries allow different projects to maintain their own set of counters. (The current library is available in $variation.) 

## Return Values

Table 1. Values returned by numset in $status  Value  |  Meaning   
---|---  
0  | CounterName was successfully initialized.   
-1  | InitialValue was out of range, CounterName not defined, or Uniface was unable to access UOBJ.TEXT.   
  
Table 2. Values commonly returned by $procerror following numset Value  |  Error constant  |  Meaning   
---|---|---  
-2 through -12 |  <UIOSERR_*> |  Errors during database I/O.   
-16 through -30 |  <UNETERR_*> |  Errors during network I/O.   
-1108  |  <UPROCERR_COUNTER> |  Uniface was unable to access UOBJ.TEXT or the counter is not defined.   
-1203  |  <UPROCERR_RANGE> |  Value out of range. The value of the counter or the initial value is incorrect.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The numset statement initializes CounterName to the value InitialValue. The statement can be used to initialize counters that are used by the numgen statement. 

![Note icon](../images/note_icon.gif)Note:  Before using the numset instruction, be sure to read the _Using counters_ section in the description of numgen. 

## Example: Resetting a Counter

The following example resets the counter NUMBERCOUNTER in the library SALES_LIBRARY to 0: 

    ; trigger: Detail
    
    numset "NUMBERCOUNTER", 0,"SALES_LIBRARY"
    commit "$UUU"
    message "Counter %%NUMBERCOUNTER in SALES_LIBRARY set to 0."

**Related Information**  

[numgen](numgen.md "Increment the value of the specified counter.")

[$variation](variation.md "Return or set the name of the library to use for the application or component.")