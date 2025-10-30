[📋 Table of Contents](../toc.md)

---

# $instancename

Return the name of the current component instance. 

$instancename

## Return Values

  * Name of current component instance in uppercase. 

  * Name of the current form in uppercase, if the form was started with run. 

  * Name of the startup shell, if no form is current (for example, in the Application Execute trigger). 

  * Empty string (""), if an error occurred. $procerror contains a negative value that identifies the exact error

Table 1. Values of $procerror Commonly Returned Following $instancenameValue  |  Error constant  |  Meaning   
---|---|---  
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. For example, there is no current instance in the Application Execute trigger. The current instance is a form started with run.   
  
## Use

Allowed in all Uniface component types.

## Example: Tracing Application Execution 

You can use the value in $instancename to help trace an application's execution. For example: 

    trigger _EXEC
    
    putmess "Started instance %%$instancename at %%$clock"
    edit
    putmess "Terminated instance %%$instancename at %%$clock"
    end ; end trigger

**Related Information**  

$instancepath

[$componentname](componentname.md "Return the name of the component from which the specified instance was created.")

[$formname](formname.md "Return the name of the current form.")