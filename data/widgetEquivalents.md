[📋 Table of Contents](../toc.md)

---

# Widget Equivalents

Although each presentation component has a set of widgets to represent fields, they are not the same. In many cases there are no direct equivalents. Even when widget names are the same, the behavior may differ.

The following table lists the widgets available for each user interface component, showing the approximate equivalents, where possible.

Table 1. Widgets Form Widgets |  Dynamic Server Page Widgets |  Static Server Page Widgets  
---|---|---  
Text Widgets  
[Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.") |  [EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.") |  [Text](Text_HTML_control.md "USP widget for a displaying and editing a single-line text field.")  
|  [TextArea](dsp_textarea.md "The TextArea DSP widget represents a field as a multi-line field containing plain text") |  [TextArea](TextArea_HTML_control.md "USP widget for displaying and editing a multi-line text field.")  
|  [StaticText](dsp_statictext.md "The StaticText DSP widget represents a field as non-editable text.") |   
|  [Password](dsp_password.md "The Password DSP widget masks the value of the field so that the value is not readable.") |   
|  [RawHTML](dsp_rawhtml.md "The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text.") |  [Raw HTML](Raw_HTML_control.md "USP widget for defining HTML elements such as frames and paragraphs, and to define dynamic behavior in scripting.")  
[Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.") |  |   
List Widgets  
[Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.") |  [DropdownList](dsp_dropdownList.md "The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices.") |  [Menu](Menu_HTML_control.md "USP widget that displays the field as a drop-down list of possible values, of which one or more can be selected.")  
[List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.") |  [ListBox](dsp_listBox.md "The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected.") |  [List](List_HTML_control.md "USP widget that displays the field as a list of possible values, of which one or more can be selected.")  
[Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.") |  |   
[Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.") |  [RadioGroup](dsp_RadioGroup.md "The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.") |  [RadioButton](Radio_Button_HTML_control.md "USP widget that displays a set of mutually exclusive choices, each of which is a radio button.")  
[Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.") |  |   
Button Widgets  
[Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.") |  [CommandButton](dsp_commandButton.md "The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.") |  [Button](Button_HTML_control.md "USP widget that enables the user to submit data or send instructions to the server by clicking a button.")  
[Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.") |  [FlatButton](dsp_FlatButton.md "The FlatButton DSP widget represents a field as hyperlink.") |  [Hyperlink](Hyperlink_HTML_control.md "USP widget for a text hyperlink. \(To use an image as a hyperlink, use the Image USP widget.\)")  
|  [PictureButton](dsp_picturebutton.md "The PictureButton DSP widget represents a field as a clickable image.") |  [Image](Image_HTML_control.md "USP widget that displays an image that can represent a hyperlink, have alternative text, or make use of other features that are not available in the picture control.")  
|  |  [FileUpload](FileUpload_HTML_control.md "USP widget that enables the user to select a file to be submitted to the server.")  
Other Widgets  
|  [AttributesOnly](dsp_attributesonly.md "The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties.") |   
[Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.") |  [Checkbox](dsp_checkbox.md "The Checkbox DSP widget represents a boolean field as check box.") |  [Checkbox](Check_Box_HTML_control.md "Widget for a Boolean field in a static server pages, which enables the user to switch between true and false by clicking the checkbox.")  
[Month Calendar](monthCalendar.md "The calendar widget displays a month calendar to enable the user to select a date.") |  [Datepicker](dsp_datepicker.md "The DatePicker DSP widget enables the user to select a date from a drop-down calendar.") |   
[Picture](Picture_1.md "The picture widget displays an image.") |  [Picture](dsp_picture.md "The Picture DSP widget displays an image.") |  [Picture](Picture_HTML_control.md "USP widget that displays an image located in a directory defined at runtime, based on assignment settings.")  
[Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.") |  |   
[Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.") |  |   
[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.") |  |   
[Label](Label.md "A label object displays text on a component.") |  |   
[Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.") |  |   
[Meter](Meter.md "The meter widget displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge.") |  |   
[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.") |  |   
[OLE Container](OLE_Container.md "The OLE container widget allows you to embed or define links to OLE objects in your Uniface applications.") |  |   
[Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.") |  |   
[Progress Bar](progressBar.md "The progress bar widget shows the progress of a lengthy operation.") |  |   
[Slider](Slider.md "A widget that allows users to enter or modify a value in a field by sliding a knob up or down a groove for which there is a previously defined range of values.") |  |   
[Spin Button](Spin_button.md "The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment.") |  |   
[Tab](Tab.md "The tab widget is a field-level widget that acts as a container for other forms, in which each tab contains a non-modal form \(contained form\) that, when activated, overlays the previous contained form.") |  |   
[Tree](Tree.md "A hierarchical representation of data used for navigating through structured data.") |  |   

**Related Information**  

Widgets: Forms and Reports

[Widgets: Dynamic Server Pages](dspWidgets_intro.md "Dynamic server page widgets determine the appearance and layout of fields and labels. Uniface provides a pre-defined set of logical widgets.")

[Widgets: Static Server Pages](HTML_controls_IS.md "Widgets for static server pages \(USPs\) are HTML controls that determine how data is represented in the web page. Compared to the widgets available for forms and dynamic server pages, HTML controls are fewer in number and have a more limited set of properties.")