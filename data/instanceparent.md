[📋 Table of Contents](../toc.md)

---

# $instanceparent

Return the name of the parent instance of the requested instance. 

$instanceparent{(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current instance (started with newinstance or activate) is used. 

## Return Values

  * Name of the parent instance of InstName when: 

    * InstName is a modal form instance that is not started from the Application Execute trigger. 

    * InstName is an attached, non-modal component instance. (A detached, non-modal component instance has no parent.) 

  * Empty string (""), in the following circumstances: 

    * InstName is a child of the application screen. For example, InstName is a detached, non-modal form instance or is a modal form instance started from the Application Execute trigger. 

    * InstName is running on a server and its parent is running on the client. In this case, InstName is considered to be a child of the application screen that belongs to the Application Server application. 

    * An error occurred. $procerror contains a negative value that identifies the exact error. 

Table 1. Values of $procerror Commonly Returned Following $instanceparentValue  |  Error constant  |  Meaning   
---|---|---  
-57  |  <UACTERR_NO_INSTANCE> |  The named instance cannot be found in the component pool.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1105  |  <UPROCERR_INSTANCE> |  The instance name provided is not valid (For more information, see the newinstance Proc statement); for example, the argument contains incorrect characters.   
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. The InstName argument was omitted and one of the following occurred:  There is no current instance, for example, in the Application Execute trigger.  The current instance is a form started with run.   
  
## Use

Allowed in all Uniface component types.

## Example: Reporting the Parent of the Current Instance 

The following example reports the current instance's parent in the message frame: 

    putmess "%%$instanceparent is the parent of %%$instancename"

**Related Information**  

newinstance

run

[$detachedinstances](detachedinstances.md "Return a list of detached instances.")

[$instancechildren](instancechildren.md "Return a list of instances attached to an instance.")