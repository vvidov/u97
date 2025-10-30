[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.02

Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches. 

Table 1. GUI Enhancements  Enhancement  |  More Information  
---|---  
You can now hide the message line in an application using the MessageLine property of the startup shell. This can be set in usys.ini or in Proc. |  [MessageLine](messageline.md "The MessageLine property determines whether the message line is displayed at the bottom of the application window. This is used to display non-obtrusive messages to the user.")  
You can set the padding around the label displayed in a command button or TabEx tab using the new padding property.  |  [Padding](padding.md "Size of the padding around the label content of a command button or TabEx tab, in pixels.")  
You can specify the size of the margin around a widget when it is attached to one or more sides of window, using the new AttachMargin property. |  [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.")  
The Check Box widget now supports the Foreground Color, Transparency, and InheritColors properties. These are applied to the associated label of the check box, not to the box itself. As a consequence, the appearance of a check box for which colors are defined may differ between 9.6.01 and 9.6.02: 

  * If a color is defined for a checkbox (using Background Color or Color), the color is only applied to the associated label. If there is no associated label, the color is no longer visible as a border around the checkbox.
  * If an index color is specified for the check box, the associated label now accurately shows both the foreground and background color. Previously, only the background color was applied.

|  [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")  
The Radio Group widget now supports the Transparency and InheritColors properties.  |  [Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.")  
The Active Tab Line Color property is now available for the TabEx widget. As a result, the behavior of the Tab Colors property has changed slightly. The active tab is no longer highlighted by a black tab line. You must now explicitly set the Active Tab Line Color to achieve this effect. |  [Active Tab Line Color](ActiveTablLineColor.md "The Active Tab Line Color widget property displays a line of the specified color at the bottom of the active tab.") [Tab Colors](TabColors.md "The Tab Colors widget property defines one or more colors that can be used for the individual tabs.")  
A primary resizable form is now displayed without a horizontal scroll bar.  This is a change in behavior. If the old behavior is desired, set the initialization setting FormPositionFromInside to on. |  [FormPositionFromInside](FormPositionFromInside.md "Determines how the client area of a primary resizable form is calculatedfrom the inside or the outside of the upper left corner of the window. In some situations, this can affect whether a horizontal scroll bar is displayed on the bottom of the window.")  
  
Table 2. Struct Enhancements Description  |  More Information  
---|---  
Struct parameters can now be passed to public operations. The default behavior is to pass Struct parameters _by reference_ in partner operations and entries, and to pass them _by value_ in public operations. It is possible to override this behavior when declaring the parameters using the byRef or byVal qualifier. |  [Struct Parameters](StructParameters.md "Structs can be passed as parameters by reference or by value. The default behavior is to pass Struct parameters by reference in partner operations and entries, and to pass them by value in public operations, but it is possible to override this behavior when declaring the parameters.") [params](params.md "Define the parameter block for an operation, entry, or global Proc.")  
A Struct variable (or any Struct expression) whose value is NULL, is now interpreted as being a collection of zero references to Structs. Previously it was interpreted as a scalar value. As a result, the $collsize Struct function can now return a value of 0. This change introduces a change of behavior when assigning Structs. For example, Struct A has 2 members name x, and Struct B has zero members named y. The following assignment will result in Struct A having zero members named x.  vStructA->x = vStructB->y Effectively, such an assignment removes all of the members named x.  |  [$collSize](collsize.md "Get the number of Struct nodes in the collection.") [Null Values](NULLValues.md "A Null value means that the value of a field, variable or parameter is undefined. Variables and parameters are implicitly initialized to Null when they are declared. For String or Struct data types, Uniface provides some special handling.")  
The Struct documentation has been changed to more clearly show the relationship between Structs and struct variables. |  [Structs](structs.md "A Struct is a tree-like data structure in memory that is used to dynamically manipulate complex data and transform it from or to XML or Uniface component data. Variables of type struct are used to access the Struct. Proc commands, access operators, and information functions enable you create, build, and manipulate the Struct.") [Struct Variables](structVariables.md "A Struct variable is a variable \(or parameter or non-database field\) of type struct that holds an ordered collection of references to zero or more Structs or Struct members.")  
  
Table 3. Other Enhancements Description  |  More Information  
---|---  
New documentation has been provided on the configuration and use of asynchronous messages for inter-component communication (also known as postmessages).  |  [Inter-Component Messaging](asynchMessaging_Intro.md "To communicate with each other asynchronously, Uniface components can send asynchronous messages \(often known as postmessages\). Components can send messages to other components running in the same Uniface Server process, in other client processes, and in shared Uniface Server processes. Messages sent between different processes are transported via the Uniface Router.")  
When using $widgetoperation to call a JavaScript function in the HTML widget with parameters, the data is mapped and translated to a JavaScript data type.  |  [$widgetoperation](widgetoperation.md "Activates a widget operation of the references widget.")  
In the JavaScript API, the uniface.DSPInstance object has been renamed to uniface.Instance, and a number of functions have also been renamed.  The old names are deprecated, although for compatibility, they still work.  |  [uniface.Instance](jsUniface_Instance.md "The uniface.Instance object provides access to selected properties and methods of the component instance that it represents.") uniface.[getInstance](jsUniface_getInstance.md "Returns a reference to the uniface.Instance object that represents a given DSP instance name on the browser.") Object.[getInstance](jsUniface_getInstance2.md "Returns a reference to the uniface.Instance object that contains the current object.")  
  
## Other Documentation Updates

The documentation has also been updated as a result of fixes for following software and documentation issues: 

  * 29680
  * 29898
  * 30085
  * 30102
  * 30109
  * 30134

For more information, see Uniface 9.6: Documentation Updates for Patches.

**Changes in Other Versions**  

What's New in Uniface 9.6.07

What's New in Uniface 9.6.06

What's New in Uniface 9.6.05

What's New in Uniface 9.6.04

What's New in Uniface 9.6.03

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")