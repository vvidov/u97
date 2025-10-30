[📋 Table of Contents](../toc.md)

---

# $instancehandle

Return the handle of the requested instance. 

$instancehandle {(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current instance is returned. 

## Return Values

  * Handle of the instance with the name InstName. 

  * NULL handle in the following circumstances: 

    * An error occurred. $procerror contains a negative value that identifies the exact error 

    * InstName is an incorrect instance name. 

    * The instance with the name InstName has been deleted. 

Table 1. Values of $procerror Commonly Returned Following $instancehandle Value |  Error constant  |  Meaning   
---|---|---  
-57  |  UACTERR_NO_INSTANCE  |  The named instance cannot be found in the component pool.   
-1101  |  UPROCERR_FIELD |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in all Uniface component types.

The following example obtains the handle myHandle which is a handle to the current component instance: 

    variables
       handle myHandle
    endvariables
    
    myHandle = $instancehandle()

**Related Information**  

Handles

[$collhandle](collhandle.md "Return the handle of the specified entity.")

$occhandle