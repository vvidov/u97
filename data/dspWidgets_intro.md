[📋 Table of Contents](../toc.md)

---

# Widgets: Dynamic Server Pages

Dynamic server page widgets determine the appearance and layout of fields and labels. Uniface provides a pre-defined set of logical widgets.

By default, all DSP widgets are mapped to the HTML control with its type property specifying the actual type of control. For more information, see [Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.") and Logical and Physical Widgets.

For each logical widget, the following information is provided:

  * Logical Widget Nameas defined in usys.ini

  * Physical Widget Nameas implemented by Uniface. Several logical widgets can be mapped to the same physical widget, but with different default properties and values 

  * Standard triggerssupported standard triggers, and whether they are executed by default

  * Extended triggerssupported extended triggers. 

![Note icon](../images/note_icon.gif)Note: These are never executed by default. They must be explicitly instructed to do so using the associated trigger property.

  * Propertiessummary tables of selected HTML and CSS properties, and the Uniface-specific widget properties.

A number of widgets are available in two variationsthe normal version, which cannot be edited in the browser, and a non-protected version that allows changes by the Uniface JavaScript API. In the normal versions of these widgets, the field syntax is set to NED (non-editable). In the non-protected versions, this restriction is removed.

**Subtopics**

  * AttributesOnly  
The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties. 
  * Checkbox  
The Checkbox DSP widget represents a boolean field as check box. 
  * CommandButton  
The CommandButton DSP widget represents a field as a button. The user can click the button to initiate an action.
  * Datepicker  
The DatePicker DSP widget enables the user to select a date from a drop-down calendar. 
  * DropdownList  
The DropdownList DSP widget represents a field as list that is displayed when the user clicks in the field. It enables the user to select one value from a list of alternative choices. 
  * DspContainer  
The DspContainer DSP widget provides a mechanism for embedding multiple DSPs in a Web page. 
  * EditBox  
The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.
  * FlatButton  
The FlatButton DSP widget represents a field as hyperlink. 
  * ListBox  
The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected. 
  * Password  
The Password DSP widget masks the value of the field so that the value is not readable.
  * Picture  
The Picture DSP widget displays an image.
  * PictureButton  
The PictureButton DSP widget represents a field as a clickable image. 
  * RadioGroup  
The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.
  * RawHTML  
The RawHTML DSP widget displays HTML-encoded data in read-only fields as formatted text. 
  * StaticText  
The StaticText DSP widget represents a field as non-editable text.
  * TextArea  
The TextArea DSP widget represents a field as a multi-line field containing plain text

**Related Information**  

Logical and Physical Widgets