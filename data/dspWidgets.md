[📋 Table of Contents](../toc.md)

---

# Widgets for Dynamic Server Pages

The Dynamic Server Page (DSP) features a rich set of widgets for presenting data in the browser. 

## Logical Widgets

Each widget is identified by a logical widget name that is mapped to physical HTML widget. Logical widget definitions may specify widget properties and their values, including standard HTML properties and CSS styling properties. 

Uniface provides a default set of logical widget definitions, but you are not restricted to these pre-defined widgets. You can define your own logical widgets in the [webwidgets] section of usys.ini. 

Some widgets are considered read-only by nature, and therefore have the field syntax set to NED (non-editable). To allow such fields to be created or changed by the Uniface JavaScript API, a non-protected (updatable) version is also provided. For more information, see Read-Only Fields in Dynamic Server Pages.

The AttributesOnly widget can be bound to any element in the layout, making it possible to address HTML elements in Proc and JavaScript. Entities and occurrences have a similar implicit AttributesOnly widget. For more information, see Entity and Occurrence Properties in Dynamic Server Pages. 

Table 1. Logical DSP Widgets Widget |  Description  
---|---  
Text Widgets  
EditBox |  Single-line text field for display and data entry.   
TextArea |  Multi-line text field for display and data entry.   
RawHTML and RawHTML_updatable |  Multi-line text field that is formatted using HTML.   
Password |  Single-line text field in which data is masked and cannot be displayed.   
StaticText and StaticText_updatable |  Multi-line text field for display.  
List Widgets  
ListBox |  List of possible values, of which one or more can be selected  
DropdownList |  List of options that is displayed when the user clicks in the field.  
RadioGroup |  List of mutually exclusive choices, each displayed as a radio button.  
Button Widgets  
CommandButton and CommandButton_updatable |  Button. The user can click the button to initiate an action.  
FlatButton and FlatButton (non-protected) |  Link that initiates an action.  
PictureButton and PictureButton_updatable |  Button with an icon or image  
Other Widgets  
Checkbox |  Check box representing a boolean value.  
DspContainer |  Abstract field for embedding multiple DSPs in a Web page.  
Datepicker |  Month calendar for picking a date.  
Picture and Picture_updatable |  Image from a file, database, or glyph  
AttributesOnly |  Abstract field used to format any layout element using Proc. It is used to bind an HTML layout element to Uniface, making it possible to manipulate its attributes using Proc.  This widget is _not_ intended to show or edit field values.  
  
## Physical Widgets

By default, the following logical widgets are mapped to HTML5 controls:

  * EditBox
  * CommandButton
  * CheckBox
  * DatePicker
  * DropdownList
  * ListBox
  * Password
  * RadioGroup
  * TextArea

Only the html:type property is set to a different value. For example, the EditBox widget is mapped to an HTML control with html:type="text", and a CommandButton to html:type="button", and so on.

Prior to Uniface 9.7, these widgets were mapped to Dojo JavaScript widgets. The JavaScript physical widgets are still delivered with Uniface. If you need to continue using these controls, you can change the logical widget mappings to point to the JavaScript controls. For more information, see [Change Widget Mappings for Dynamic Server Pages](changeDspWidgetImplementations.md "Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them.").

There are some differences in the runtime appearance and behavior between the HTML controls and the JavaScript widgets: 

  * The appearance depends on the browser and operating system. This is especially noticeable for the date picker widget, which looks completely different on Windows, Android, and iOS. 

  * Some browsers do not currently support all HTM5 controls. For example, the data picker is not supported by Microsoft Internet Exporer or Mozilla Firefox. In this case, the widget is rendered as a input text box.

  * When browser-side syntax checking is enabled, for HTML5 controls, an error message is displayed only if a bound error element is present in the layout (this must be manually added), or an OnSyntaxError web trigger has been defined. In JavaScript controls, a balloon with the error message is automatically displayed. 

## Widgets in the Layout

Widgets are included in the layout by copying objects (primarily fields) from the component structure to the HTML layout of the component. This results in an HTML element that is bound to the field (or occurrence, or entity) by an id attribute, such as ufld:NAME.ENTITY.MODEL.

In the graphical Server Page Layout Editor, almost all elements are represented by an EditBox, even if they are defined as a check box, command button, and date picker. This is because many logical widgets are based on the same physical widget, with only the html:type property specifying a different value. The properties are only applied at run time, so it is not possible to distinguish between these widgets in the graphical Server Page Layout Editor.

![Note icon](../images/note_icon.gif)Note: Prior to 9.7.01, a type="text" attribute was added to the bound HTML element in the layout. This can be a problem for the Password widget because it will prevent the password from being masked at runtime. To use the HTML5 widget in a DSP that was created prior to Uniface 9.7, you need to remove this attribute from the layout.

## Widget Properties

Any HTML or style property can be applied to a DSP widget, even those that are browser-specific. There is a small set of widget properties that are Uniface-specific. These are used by Uniface to generate HTML and JavaScript to control the behavior of the widget. 

For each widget, you can set properties that control its appearance and behavior. Uniface applies properties in the following order of precedence:

  1. Properties set dynamically at runtime using JavaScript and Proc.

  2. Properties added manually in the HTML layout. 

  3. Properties set declaratively in the Widget Properties dialog. 

  4. Default properties in usys.ini.

Thus default properties are only applied if they have not been overridden in the DSP object or at runtime.

For more information on attributes supported by HTML controls, see <

**Subtopics**

  * [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md)  
DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.
  * Setting DSP Widget Properties  

  * [Change Widget Mappings for Dynamic Server Pages](changeDspWidgetImplementations.md)  
Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them. 

**Related Information**  

Logical and Physical Widgets

Widgets: Dynamic Server Pages

[Controlling the Load Order of JavaScript and CSS](ControlLoadOrderofJSandCSS.md "It is possible to insert your own JavaScript and CSS into the HTML that Uniface generates for dynamic server pages.")

[Change Widget Mappings for Dynamic Server Pages](changeDspWidgetImplementations.md "Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them.")