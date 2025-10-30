[📋 Table of Contents](../toc.md)

---

# $formmodality

Return an indication of the form modality for the requested form instance. 

$formmodality{(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter or indirect reference to a field containing the name. If omitted, the modality of the current form instance is returned. 

## Return Values

Table 1. Values returned by $formmodalityValue  |  Meaning   
---|---  
1  | _InstName_ is a modal form.   
0  | _InstName_ is a non-modal form.   
""  |  An error occurred.   
  
If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $formmodalityValue  |  Error constant  |  Meaning   
---|---|---  
-57  |  <UACTERR_NO_INSTANCE> |  The named instance cannot be found in the component pool.   
-1105  |  <UPROCERR_INSTANCE> |  The instance name provided is not valid (For more information, see the  newinstance  Proc statement); for example, the argument contains incorrect characters.   
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. For example, $formmodality was used without the _InstName_ argument and no instance is current.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

The following example puts a message in the message frame that indicates if the current instance was started as a modal or non-modal form: 

    if ($formmodality = 1)
       putmess "%%$instancename is modal."
    else
       putmess "%%$instancename is non-modal"
    endif

**Related Information**  

activate

newinstance

run