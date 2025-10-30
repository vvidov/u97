[📋 Table of Contents](../toc.md)

---

#  OnSyntaxErrorResolved

The OnSyntaxErrorResolved web trigger is used to customize behavior when a field syntax error has been corrected.

webtrigger OnSyntaxErrorResolved  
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

The OnSyntaxErrorResolved trigger can return undefined (no return value), true, or false.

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

When an error is corrected (that is, when a field was in error and now is not), the OnSyntaxErrorResolved trigger is executed, if implemented for the field. It enables you to reverse any effects that you may have implemented in the OnSyntaxError web trigger, when an error was first detected.

If the OnSyntaxError trigger has been implemented on the same field, and returns true or nothing, then any highlighting and error labels will be hidden after the OnSyntaxErrorResolved trigger completes. 

**Related Information**  

Syntax Checking in Dynamic Server Pages

OnSyntaxError