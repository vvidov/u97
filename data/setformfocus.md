[📋 Table of Contents](../toc.md)

---

# setformfocus

Set the focus to the specified component instance. 

setformfocus {InstanceName} 

## Parameters

InstNamename of a form instance in the component pool.; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to the string. 

  * If omitted, focus is set to the current form instanceInstanceName. 

  * If longer than 16 characters, the form name is truncated to that length. Trailing blanks are removed. 

  * If InstanceName does not currently have focus, Uniface activates the Form Loses Focus trigger of the form instance that loses focus and Form Gets Focus trigger of the form instance that receives focus.

## Return Values

Table 1. Values Returned by setformfocus in $status  Value  |  Meaning   
---|---  
0  |  Focus change requested from component manager.   
< 0  |  An error occurred. $procerror contains the exact error.   
-1  |  InstName is not in the component pool or is not correct (field or variable not found, or the string is not a valid instance name)   
-2  |  A modal form has focus; setformfocus cannot be used to change the focus.   
  
Table 2. Values Commonly Returned by $procerror Following setformfocus Value  |  Error constant  |  Meaning   
---|---|---  
 |  <UNETERR_*> (-16 through -30)  |  Errors during network I/O.   
-57  |  <UACTERR_NO_INSTANCE> |  The named instance cannot be found in the component pool.   
-405  |  <UMISERR_SETFORMFOCUS> |  Modal form has focus. In this case, setformfocus cannot be used to change the focus.   
  
## Use

Allowed in form components, and in service, session service, entity service, and report components that are not self-contained. 

## Description

The setformfocus statement sends an asynchronous request to the component manager to set the form focus to the requested form instance. For example, it can be used to change form focus in a master-detail construction. (For an example, see [postmessage](postmessage.md "Send a message from one component instance to another.").)

To set focus to a form that represents a page of a tab widget, assign the instance name of the desired form to the tab widget field. However, you can also use the setformfocus statement with the instance name of a contained form to make that page active. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use setformfocus in the Form Gets Focus or Form Loses Focus triggers, or in processing that is initiated in these triggers. Doing so can cause your application or the operating system to stop responding. 

**Related Information**  

[$formfocus](formfocus.md "Return the name of the form instance that has focus.")