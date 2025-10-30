[📋 Table of Contents](../toc.md)

---

# Widgets for Forms and Reports

The standard widgets for forms and reports are logical widgets that are supplied by Uniface. 

Table 1. Standard Logical Widgets for Forms and ReportsWidget Type |  Description  
---|---  
[Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.") | Used to select one of two or three previously defined values  
[Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.") | Used to enter and display a standard color   
[Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.") | Displays a list of system or Web colors.   
[Combo Box](Combo_box.md "The combo box widget that allows users to select one item from a previously defined list, or enter their own data instead.") | Used to select one item from a previously defined list, or enter user-defined data instead  
[Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.") | Button that performs an action when clicked  
DragSource | Source for drag and drop behavior. For more information, see [Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.").  
DropTarget | Target for drag and drop behavior. For more information, see [Drag-and-Drop](Drag_and_drop.md "The drag-and-drop widget enables the user to transfer values or perform other actions by dragging an object from one widget and dropping it on another.").  
[Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.") | Used to select one value from a list of alternative choices  
[Edit Box](Edit_box.md "The edit box widget represents a text field and can be used to display and enter data.") | Used to enter and edit text; supports proportional fonts and can handle all Uniface data types except Image  
[Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.") | Used to embed a form within another form.   
[Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.") | Represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet   
HeaderButton | Button that performs an action when clicked  
[Hyperlink](Hyperlink_1.md "The hyperlink widget activates the Detail trigger for the corresponding field.") | Activates the Detail trigger for the corresponding field  
[Label](Label.md "A label object displays text on a component.") | \--  
[List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.") | Represents a field as a permanently open list of possible values, of which one or more can be selected  
[Map](Map.md "The map widget defines areas of an image field that are potentially sensitive to mouse action.") | Defines an area on an image that lets the developer react to the end user clicking on that area  
[Meter](Meter.md "The meter widget displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge.") | Displays the value of a field by representing the value as the hand of a gauge for which there is a predefined range of values marked around the outer edge  
Message Box | Edit box that displays text in a dialog box  
[Month Calendar](monthCalendar.md "The calendar widget displays a month calendar to enable the user to select a date.") | umonthcalendar  
NoEditBox | Edit box that displays text but does not allow editing.   
[OCX Container](OCX_container.md "An OCX container widget enables you to use Microsoft OCX controls on your form components. You can define any OCX control installed on your system and map OCX properties and OCX events to fields and triggers. You can use Proc to activate OCX methods and let the OCX control activate extended triggers.") | Embeds OCXs in Uniface applications  
[OLE Container](OLE_Container.md "The OLE container widget allows you to embed or define links to OLE objects in your Uniface applications.") | Embeds or defines links to OLE objects in Uniface applications  
[Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.") | Displays streaming text data, including unicode-encoded data.  
[Picture](Picture_1.md "The picture widget displays an image.") | Displays an image  
[Progress Bar](progressBar.md "The progress bar widget shows the progress of a lengthy operation.") | Shows the progress of a lengthy operation.  
[Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.") | Displays values as a set of mutually exclusive choices, each of which is displayed as a radio button  
[Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.") | Used to edit and store rich text, including font and color attributes, as RTF   
[Slider](Slider.md "A widget that allows users to enter or modify a value in a field by sliding a knob up or down a groove for which there is a previously defined range of values.") | Used to enter or modify a value in a field by sliding a knob up or down a groove for which there is a previously defined range of values  
[Spin Button](Spin_button.md "The spin button widget displays an integer or floating point value, and allows users to increase or decrease the value by a specified increment.") | Displays an integer or floating point value, and which allows users to increase or decrease the value by a specified increment  
Tab | Activates non-modal forms as tab pages; only available at the field level  
Tree | Hierarchically respresents data; used for navigation through structured data  
UnifaceButton | Uniface 3-D command button, with image and alignment functionality   
  
**Subtopics**

  * Widgets and Character Mode  
If you create components that are intended for use in a character mode environment, be economical with the amount of text you display in each label and widget.
  * [Widget Fonts](FONTS.md)  
A font in Uniface has a logical name and a physical name. The physical font names are system-specific. The logical font names are mapped to their physical names in the initialization file for the GUI. You can specify the font to use for both the data displayed in a widget and the widget label.
  * Unifields  
Unifields are field-level user interface elements that work identically in Windows and character mode. They are field representations, rather than widgets, and support only basic video attributes (bright, underline, inverse, and blink). They do not support proportional fonts or other properties. 
  * [Password Fields](passwordFields.md)  
In password fields, the content of the field is not displayed. In Uniface you define a password field by setting the field syntax to NDI (No Display) and using an Edit Box widget for the field.
  * [Open Widget Interface](OWI.md)  
Physical widgets for forms and reports are implemented using the Open Widget Interface (OWI). The OWI is an API that defines how widgets are included in Uniface components and how they interact with data. 
  * Defining Widgets in Forms and Reports  
Use widgets in forms and reports to represent fields and to control how users can use the data in those fields. 

**Related Information**  

Logical and Physical Widgets