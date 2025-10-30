[📋 Table of Contents](../toc.md)

---

# Define DSP Widget Properties

Set the CSS, HTML, and Uniface properties of the current dynamic server page widget.

The properties that you can set depend on the type of widget. Most properties are standard CSS and HTML properties.

For many properties you can select a property value, either from the drop-down list or by clicking the button (...) to the right of the field. 

The Syntax hint provides additional information on the syntax expected for the specific property. 

## Fields

Links to the relevant W3C property and attribute descriptions are provided in the widget descriptions:

Table 1. Logical DSP Widgets Widget |  Description  
---|---  
Text Widgets  
[EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.") |  Single-line text field for display and data entry.   
[TextArea](dsp_textarea.md "The TextArea DSP widget represents a field as a multi-line field containing plain text") |  Multi-line text field for display and data entry.   
[RawHTML](dsp_rawhtml.md "The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text.") and RawHTML_updatable |  Multi-line text field that is formatted using HTML.   
[Password](dsp_password.md "The Password DSP widget masks the value of the field so that the value is not readable.") |  Single-line text field in which data is masked and cannot be displayed.   
[StaticText](dsp_statictext.md "The StaticText DSP widget represents a field as non-editable text.") and StaticText_updatable |  Multi-line text field for display.  
List Widgets  
[ListBox](dsp_listBox.md "The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected.") |  List of possible values, of which one or more can be selected  
[DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.") |  List of options that is displayed when the user clicks in the field.  
[RadioGroup](dsp_RadioGroup.md "The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.") |  List of mutually exclusive choices, each displayed as a radio button.  
Button Widgets  
[CommandButton](dsp_commandButton.md "The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.") and CommandButton_updatable |  Button. The user can click the button to initiate an action.  
[FlatButton](dsp_FlatButton.md "The FlatButton DSP widget represents a field as hyperlink.") and FlatButton (non-protected) |  Link that initiates an action.  
[PictureButton](dsp_picturebutton.md "The PictureButton DSP widget represents a field as a clickable image.") and PictureButton_updatable |  Button with an icon or image  
Other Widgets  
[Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.") |  Check box representing a boolean value.  
[DspContainer](dsp_dspContainer.md "The DspContainer DSP widget provides a mechanism for embedding multiple DSPs in a Web page.") |  Abstract field for embedding multiple DSPs in a Web page.  
[Datepicker](dsp_datepicker.md "The DatePicker DSP widget enables the user to select a date from a drop-down calendar.") |  Month calendar for picking a date.  
[Picture](dsp_picture.md "The Picture DSP widget displays an image.") and Picture_updatable |  Image from a file, database, or glyph  
[AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.") |  Abstract field used to format any layout element using Proc. It is used to bind an HTML layout element to Uniface, making it possible to manipulate its attributes using Proc.  This widget is _not_ intended to show or edit field values.  
  
**Related Information**  

[Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.")