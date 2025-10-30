[📋 Table of Contents](../toc.md)

---

# Form Loses Focus

For handling the event of a form losing focus. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  FRLF  
Default Proc|  udefault.xml  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  If $status is less than 0, the form does not lose focus.   
  
## Trigger Activation

The Form Loses Focus trigger can be activated in several ways: 

  * When a mouse click positions the cursor in another form, before that form gains focus, the Form Loses Focus trigger of the current form is activated. 

  * When the Accept or Quit trigger completes successfully, the Form Loses Focus trigger is activated after the Execute trigger completes (that is, any code following edit or display). 

  * When a setformfocus statement requesting focus for another form is executed, the Form Loses Focus trigger of the current form is activated before focus moves to the new form. 

The Form Loses Focus trigger is not activated when the form is left with an exit statement. 

## Description

The Form Loses Focus trigger is typically used to verify the data to ensure that it is complete or correct before the form loses focus. 

![Caution icon](../images/caution_icon.jpg)Caution:

Do not change focus using the Form Loses Focus trigger. For example, you should not use Proc instructions such as setformfocus or $prompt, display a dialog box, or activate another component instance in this trigger. 

## Example: Displaying an Error Message

In the following example, FLD1 cannot be empty. The Form Loses Focus trigger is used to define the error message, but should not be used to display the error dialog, because this would change the focus. 

     ;Form Loses Focus trigger
    if FLD1 = ""
      postmessage $instancename, "DialogShow", "FLD1 must have a value"
    endif

The postmessage statement causes the Asynchronous Interrupt trigger to be fired, so you can use this trigger to display the error dialog.

     ; Asynchronous Interrupt trigger
    if ($msgid="DialogShow")
       message/error $msgdata
    endif

## Example: Communicating with a Parent Instance

The following example sends a message to the parent form when the current form loses focus: 

     postmessage $instanceparent,"LOSING FOCUS", $instancename

**Related Information**  

[Form Gets Focus](FormGetsFocus.md "For handling the event of a form component getting focus.")

[Asynchronous Interrupt (Component)](AsynchronousInterrupt2.md "Location for handling, at the component level, asynchronous interrupts that come from outside the application.")

setformfocus