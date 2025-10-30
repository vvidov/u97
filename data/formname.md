[📋 Table of Contents](../toc.md)

---

# $formname

Return the name of the current form. 

$formname

## Return Values

  * Name of the current form in uppercase, if the form was started with run. 

  * Name of the instance in uppercase, if the form was started with newinstance or activate. 

  * Name of the startup shell, if no form is current (for example, in the Application Execute trigger).

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $formname function is useful if you want to restrict the use of global Procs to a particular set of forms. 

## Example: Tracing Application Execution 

You can use the value in $formname to help trace an application's execution. For example: 

    ; trigger: Execute
    
    putmess "Started form %%$formname at %%$clock"
    edit
    putmess "Terminated form %%$formname at %%$clock"

**Related Information**  

[$componentname](componentname.md "Return the name of the component from which the specified instance was created.")

$instancename