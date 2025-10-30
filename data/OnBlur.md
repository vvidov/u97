[📋 Table of Contents](../toc.md)

---

# OnBlur

The OnBlur web trigger is used to program behavior when the DSP widget loses focus. 

webtrigger OnBlur  
     Optional scope block  
     Optional variables block         
     javascript  
          Javascript to implement the client-side trigger  
     endjavascript  
end  

## Parameters

None

## Description

If defined, the OnBlur trigger is fired when the user tabs or clicks away from a field in a DSP. It can be used to reverse the effects applied by the OnFocus trigger.

## Applicable Widgets

This trigger is applicable only on HTML-based widgets that can get and lose focus. It is not available on Dojo widgets.

  * [AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.")
  * [CommandButton](dsp_commandButton.md "The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.")
  * [Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.")
  * [Datepicker](dsp_datepicker.md "The DatePicker DSP widget enables the user to select a date from a drop-down calendar.")
  * [DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.")
  * [EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.")
  * [ListBox](dsp_listBox.md "The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected.")
  * [Password](dsp_password.md "The Password DSP widget masks the value of the field so that the value is not readable.")
  * [RadioGroup](dsp_RadioGroup.md "The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.")
  * [TextArea](dsp_textarea.md "The TextArea DSP widget represents a field as a multi-line field containing plain text")

## Example: Using OnBlur

In the following example, the trigger prevents the user from moving to another field if the entered data in the field incorrectly.

     ; On ID field
    webtrigger OnBlur
       scope
    output
    endscope
    javascript
        //
        if (this.getError() !== null) {
            this.focus();
        }
    endjavascript
    end