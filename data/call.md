[📋 Table of Contents](../toc.md)

---

# call

Execute the specified entry or global Proc. 

call {Library::}LitEntryName{( ArgumentList )} 

## Parameters

  * Librarylibrary containing the global Proc module. If not specified, the default library is used.

  * LitEntryNameliteral name of a module declared on an entry statement; do not enclose LitEntryName in double quotation marks ("). 

  * ArgumentListcomma-separated list of arguments to the module. The number of arguments supplied must match the number and type of parameters defined with the params statement for the LitEntryName. If the data type of an argument does not match the type of the corresponding parameter, Uniface attempts to convert the data to the proper type. 

The ArgumentList is of the form: 

Argument 1 , Argument 2 , ... , Argument n 

## Return Values

Table 1. Values returned in $status Value |  Description  
---|---  
-1 |  An error occurred. $procerror contains the exact error.  Values of parameters with direction OUT and INOUT must be considered to be undefined in the component that called LitEntryName.   
0 |  $status has not been assigned a value, no value is returned by the called module, or there is no return statement present.   
>0 |  Value returned by the Proc module that was called. (Since Uniface expects -1 to be an error, it is not a good idea to return that value from the called Proc module.)   
  
![Note icon](../images/note_icon.gif)Note:  The value in $status can affect the way the structure editor behaves when it is activating a sequence of triggers. If you call a Proc module in a trigger, make sure that the value returned by the Proc module does not adversely affect the structure editor. 

Table 2. Values Returned in $procerror Following call Value  |  Symbolic error  |  Meaning   
---|---|---  
-1109  |  UPROCERR_ENTRY |  The entry name specified cannot be found.   
-1113  |  UPROCERR_PARAMETER |  Parameter name not valid or not defined.   
-1122 |  UPROCERR_NARGUMENTS  |  Wrong number of arguments.   
  
## Use

Allowed in all Uniface component types.

However, calling a global Proc is not allowed in self-contained services and reports. 

## Description

In specifying the argument list:

  * When the module expects a basic parameter (that is, a field, component variable, or a named parameter) with direction IN, the corresponding argument in ArgumentList can be a constant, a field, an indirect reference to a field, a variable, or a function. The argument's value is placed in the module's parameter at the start of the module. 

  * When the module expects a basic parameter with direction INOUT, the corresponding argument in ArgumentList can be a field, an indirect reference to a field, a variable, or a function to which a value can be assigned. The argument's value is placed in the module's parameter at the start of the module; the value in the module at its end is returned to the field, variable, or function. 

  * When the module expects a basic parameter with direction OUT, the corresponding argument in ArgumentList can be a field, an indirect reference to a field a variable, or a function to which a value can be assigned. The value in the module at its end is returned to the field, variable, or function. 

## Locating the Called Module

When resolving a call statement, the called module is searched for in this order: 

  1. In the triggers of the component (for a local Proc module). 

  2. In the library specified in the component properties (for a global Proc). 

  3. In the library specified in the startup shell properties (for a global Proc). 

  4. In the library SYSTEM_LIBRARY (for a global Proc). 

For more information, see Compilation Process.. 

     ; Local Proc 
    entry LSTORE
      store
      if ($status < 0)
          message "Store error!"
          rollback
    else
          message "Store done."
          commit
    endif
    end ; module LSTORE

     ; trigger: Store
    call LSTORE
    return ($status)

     ; trigger: Accept
    if ($formdbmod = 1)
      call LSTORE
    endif
    return ($status)

Table 3. History Version |  Change  
---|---  
9.5.01 |  Introduced the use of a double-colon (::) rather than a single colon (:) when specifying a library. The use of a single colon is no longer supported.