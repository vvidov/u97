[📋 Table of Contents](../toc.md)

---

# $instancevalidation

Identify whether data in the component instance requires validation. 

$instancevalidation{(InstName)} 

## Parameters

InstNamecomponent instance name; optional; can be a literal name, string, variable, function, parameter, or indirect reference to a field containing the name. If omitted, the current instance is returned. 

## Return Values

Table 1. Values returned in $instancevalidation Value  |  Meaning   
---|---  
""  | An error occurred. $procerror contains the exact error.   
0  | 

  * No data has been modified. 
  * All the data has already been successfully validated. 

You can check the value of $instancemod to determine which of these situations applies.   
1  | Data requires validation.   
  
Table 2. Values of $procerror Commonly Returned Following $instancevalidationValue  |  Error constant  |  Meaning   
---|---|---  
-57  |  <UACTERR_NO_INSTANCE> |  The named instance cannot be found in the component pool.   
-1101  |  <UPROCERR_FIELD> |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
-1105  |  <UPROCERR_INSTANCE> |  The instance name provided is not valid. (See the newinstance Proc statement for more information.) For example, the argument contains incorrect characters.   
-1304  |  <UPROCERR_UNKNOWN_CONTEXT> |  Function not allowed, unknown context. The InstName argument was omitted and one of the following occurred:  There is no current instance, for example, in the Application Execute trigger.  The current instance is a form started with run.   
  
## Use

Allowed in form and service components (and in report components that are not self-contained). 

## Description

The function $instancevalidation checks if any occurrence in the current component instance requires validation. This can be viewed as an inclusive OR of $occvalidation for all occurrences in the instance. 

## Example: Checking the Validation Status of a Form

The following example uses $instancevalidation to check the validation status of the current form: 

    if ($instancevalidation = 1)
       message/info "Some data has not been validated."
    endif

**Related Information**  

validate

[$fieldvalidation](fieldvalidation.md "Identify whether a field requires validation.")

[$instancemod](instancemod.md "Return the modification status of data in the current component instance.")

$instancevalidation

$keyvalidation

$occvalidation