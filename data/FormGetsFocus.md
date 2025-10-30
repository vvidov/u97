[📋 Table of Contents](../toc.md)

---

# Form Gets Focus

For handling the event of a form component getting focus. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  FRGF  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Form Gets Focus trigger can be activated in several ways: 

  * When a mouse click positions the cursor in the current form (whether or not it is minimized), after the Form Loses Focus trigger of the previous form completes successfully. 

  * When a form receives focus after a form that previously had focus stops, for example, following ^ACCEPT, return, and so on. (This occurs even if the form receiving focus is minimized.) 

  * When a setformfocus statement requesting focus for this form is executed. 

## Description

The Form Gets Focus trigger is typically used to perform actions that are needed when a form gets focus. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not use the Form Gets Focus trigger to change focus. For example, you should not use Proc instructions such as setformfocus or $prompt, display a dialog box, or activate another component instance in this trigger. 

## Example: Communicating with a Parent Instance

The following example sends a message to the parent form when the current form get focus: 

     if ($instanceparent != "")
       postmessage $instanceparent, "GETTING FOCUS", $instancename
    endif

**Related Information**  

Form Loses Focus

setformfocus