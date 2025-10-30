[📋 Table of Contents](../toc.md)

---

#  OnSyntaxError

The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.

webtrigger OnSyntaxError  
scope  
     input  
endscope  
  
Optional variables block  
  
javascript  
     Your JavaScript code here  
endjavascript  
end  

## Parameters

None

## Return Values

The OnSyntaxError trigger can return undefined (no return value), true, or false.

If Javascript false is returned, the default error handling is suppressed. Thus, if bound error elements are present in the layout, they are not displayed, and the default error styling is not applied.

If no return value is defined, or any other value is returned, the default syntax error handling continues as normal after the OnSyntaxError trigger is executed. 

## Widgets

  * [Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.")
  * [Datepicker](dsp_datepicker.md "The DatePicker DSP widget enables the user to select a date from a drop-down calendar.")
  * [DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.")
  * [EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.")
  * [ListBox](dsp_listBox.md "The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected.")
  * [Password](dsp_password.md "The Password DSP widget masks the value of the field so that the value is not readable.")
  * [RadioGroup](dsp_RadioGroup.md "The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.")
  * [TextArea](dsp_textarea.md "The TextArea DSP widget represents a field as a multi-line field containing plain text")

## Description

When client-side syntax error checking is enabled (by the field's ClientSyntaxCheck property) and the user makes an error in entering data in the field, the OnSyntaxError trigger is executed, and some classes are added to the field.

If there is no OnSyntaxError trigger, or it does NOT return false:

  * If there is a bound error element (such as <span uflderror:FIELD.ENTITY.MODEL/>) present in the layout, it is filled with the error text and a class is applied.

  * Widget-specific error display functionality is invoked. 

Only Dojo widgets have a widget-specific error display, in the form of a text balloon. 

If you want to handle the error in a different way, you can use the OnSyntaxError web trigger to disable the default error handling and provide your own solution. For example, you could add a line to the beginning or end of the page indicating that there were syntax errors detected, or add some kind of visual indicator to mandatary fields with missing data, and so on. 

You can use the OnSyntaxErrorResolved trigger to reverse any effects defined in the OnSyntaxError trigger. For more information, see [OnSyntaxErrorResolved](OnSyntaxErrorResolved.md "The OnSyntaxErrorResolved web trigger is used to customize behavior when a field syntax error has been corrected.").

## Example: Custom Syntax Error Handling

The following example displays a JavaScript alert box with details of the syntax error.

     webtrigger OnSyntaxError
    scope
      input
    endscope
    
    javascript 
      var str = 'OnSyntaxError trigger' + '\n';
      str += 'Exception code: ' + this.getError().exceptionCode + '\n';
      str += 'Message: ' + this.getError().message + '\n';
      str += 'Value in error: ' + this.getError().valueInError + '\n';
      str += 'Value: ' + this.getValue() + '\n';
      str += 'Field Name: ' + this.getName() + '\n';
      str += 'Label: ' + this.getLabel().getValue() + '\n';
      str += 'Syntax: ' + JSON.stringify(this.getDeclarativeSyntax()) + '\n';
      alert(str);
      return true
    endjavascript
    end ; OnSyntaxError 

Assume that the user enters a string into a numeric field called Age. The resulting alert box would look something like this:

![JavaScript alert box for fiels syntax error](../images/onSyntaxErrorAlert.png)

**Related Information**  

Syntax Checking in Dynamic Server Pages

[OnSyntaxErrorResolved](OnSyntaxErrorResolved.md "The OnSyntaxErrorResolved web trigger is used to customize behavior when a field syntax error has been corrected.")