[📋 Table of Contents](../toc.md)

---

# OnFocus

The OnFocus web trigger is used to program behavior when the DSP widget gets focus. 

webtrigger OnFocus  
     Optional scope block  
     Optional variables block         
     javascript  
          Javascript to implement the client-side trigger  
     endjavascript  
end  

## Parameters

None

## Description

If defined, the OnFocus trigger is fired when the widget receives focus, by the user tabbing to or clicking on a field in a DSP. The OnBlur trigger can be used to reverse the effects caused by the OnFocus trigger.

## Widgets

This trigger is applicable only on HTML-based widgets that can get and lose focus. It is not available on Dojo widgets.

  * [AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.")
  * [Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.")
  * [CommandButton](dsp_commandButton.md "The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.")
  * [Datepicker](dsp_datepicker.md "The DatePicker DSP widget enables the user to select a date from a drop-down calendar.")
  * [DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.")
  * [EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.")
  * [ListBox](dsp_listBox.md "The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected.")
  * [RadioGroup](dsp_RadioGroup.md "The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.")
  * [Password](dsp_password.md "The Password DSP widget masks the value of the field so that the value is not readable.")
  * [TextArea](dsp_textarea.md "The TextArea DSP widget represents a field as a multi-line field containing plain text")

## Example: Using OnFocus

A Javascript trigger displays a <div> element as a popup when the field gets the focus. For example, an HTML <div> element is defined in the layout as:

     <div id="popover" style="visibility: hidden;">Use uppercase letters only.</div>

The following OnFocus trigger displays the element:

     webtrigger onfocus
    scope
    output
    endscope
    javascript
        document.getElementById('popover').style.visibility = 'visible';
    endjavascript
    end

The effect can be reversed in the OnBlur trigger:

     webtrigger OnBlur
    javascript
        document.getElementById('popover').style.visibility = 'hidden';
    endjavascript
    end

**Related Information**  

[OnBlur](OnBlur.md "The OnBlur web trigger is used to program behavior when the DSP widget loses focus.")