[📋 Table of Contents](../toc.md)

---

# $fieldprofile

Return a value that indicates whether the user has entered a profile character in a field. 

$fieldprofile(Field)

## Parameters

Fieldfield name; can be a literal name, or a string, variable, function, parameter, or indirect reference to a field. It can optionally contain a qualified field name, for example MYFLD.MYENT. 

## Return Values

Table 1. Values Returned by $fieldprofileValue  |  Meaning   
---|---  
1  |  A profile character has been entered.   
0  |  No profile character has been entered.   
""  |  An error occurred.   
  
If an error occurs, $procerror contains a negative value that identifies the exact error. 

Table 2. Values of $procerror Commonly Returned Following $fieldprofileValue  |  Error constant  |  Meaning   
---|---|---  
-1101  |  UPROCERR_FIELD  |  An incorrect field name was provided; either the field name is not valid syntactically or the field is not available in the component.   
  
## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $fieldprofile function only returns a meaningful value when the user leaves the current field or has left the referenced field. 

When using $fieldprofile to check the current field, it is best used in the Validate Field or Leave Field triggers. 

## Example: Calling Proc Modules 

In this example, $fieldprofile is used to call either a search Proc module or a retrieve Proc module. The command button's field characteristics must be set to Boilerplate. This allows the command button to receive focus and reactivate the structure editor. 

    ; Detail trigger of SEARCH command button.
    ; PROFILE is a non-database field used for
    ; entering search profiles.
    
    if ($fieldprofile("PROFILE") = 0)
       call lp_fetch
    elseif ($fieldprofile("PROFILE") = 1)
       call lp_search
    else
       call lp_error
    endif