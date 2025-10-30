[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.7.01

Uniface 9.7.01 introduces a modernized user interface and Windows GUI enhancements, web enhancements to support mobile platforms, and currency features that include support for Uniface 10 and new DBMS connectors. 

  * Modernization and GUI
  * Web and Mobile
  * Database and Currency
  * Other Changes

## Modernization and GUI

The Uniface Development Environment features a modernized user interface, with a new Start Page and a refreshed appearance to match Windows 8 and Windows 10, with their colored blocks and flat appearance. To support this, enhancements have been made that allow you to style area frames, entities, buttons, and the grid widget. You can also better manage the layout of a form when it is resized. 

![Tip icon](../images/tip_icon.jpg)Tip: More information on these enhancements is available in blogs on uniface.info.

Table 1. What's New in 9.7.01: Modernization and Windows GUI Enhancements Description |  More Information  
---|---  
The Development Environment features a new Start Page that provides quick access to the editors you need to build different types of applications.  Colors and buttons in the user interface of the Development Environment and Debugger have also been changed. To support this, new definitions have been added to the [screen] and [widgets] section of usys.ini file.  |  Uniface Development Environment [[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..") and [[screen]](_screen__1056F3C131F04520A60312AFD7F6BA14.html "The \[screen\] section of the initialization file defines the fonts used in the GUI user interface and additional settings for screen display.")  
Area frames and the default entity widget have been significantly enhanced with new styling properties. These enable you to apply a flat border and set its color, shade the background in different colors, and apply a colored drop shadow. For example: ![Default entity widget with turquoise flat frame with rounded corners, background shading from light blue to green. and a turquoise drop shadow.](../images/entitycolorprops.png) |  [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.") [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.")  
The new properties are:

  * BackColorFill (Gradient Fill Style)
  * GradientStart
  * BackColorStart
  * DropShadowColor
  * BorderType
  * BorderColor
  * BorderRadius

For area frames, the new properties can be set only in the application initialization file.  For entity frames, they can be set in the initialization file, in the More Properties dialog of the widget properties, and using $entityproperties in Proc. Properties set in the initialization file can be overridden by setting them declaratively in the Development Environment, or in Proc. |  [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
[GradientStart](GradientStart.md "The GradientStart property defines the edge of the area frame or entity from which to start shading the gradient background color. The shading ends at the opposite side.")  
[BackColorStart](BackColorStart.md "The BackColorStart widget property determines the color to use at the start of a gradient background in an area frame for entity. The default is white.")  
[DropShadowColor](DropShadowColor.md "The DropShadowColor property causes the area frame or entity to be displayed with a 4-pixel shadow of the specified color to the right and bottom of the object.")  
[BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")  
[BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.")  
[BorderRadius](BorderRadius.md "The BorderRadius property causes the border of the area frame or entity to have rounded corners. The degree of rounding is determined by the value of the property.")  
  
For area frames, the new properties can be set only in the application initialization file. A new [areaframes] section can be used to define the styling of area frames.  Area frames can be given a name. In the initialization file, you can set properties for all frames that have the same name. Frames that do not have a name get the default name of FRAME.  |  [Area Frames](areaAndLineFrames.md "Area frames are rectangles that can be used to group, separate, or decorate the contents of a form or report component.") [[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.")  
For entities, you can set properties for the default entity widget using the defentity setting in either the [application] section or the[entities] section of the initialization file.  In the new [entities] section, you can also define default styling for entities based on their name and, optionally, the component name.  |  [Default Entity Widget](DefEntityWin.md "In Form components on Windows, when Widget Type = none, the entity uses a multi-occurrence list \(with a minimum of one occurrence\) as the default entity-level widget.") [[entities]](_entities__009CB4B5DE7A47129E50771977D9403A.html "The \[entities\] section is used to set widget properties for the default entity widget used to represent entities in form components on Windows. It is possible to set the widget properties for the widget, for specific entities, for all entities with the same name, or for an entity in a specific form component.") [DefEntity](DEFENTITY.md "Sets the widget properties of the default entity widget in Form and Report components. Windows only.")  
In addition to the new styling properties, the default entity widget now supports the Attach and AttachMargin properties. This allows the entity to be resized when the form is resized. |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") [AttachMargin](AttachMargin.md "Size of the margin, on all sides of the widget, when it is attached to at least one window border.")  
For the Grid widget, it is now possible to style the grid border using the BorderType, BorderColor. and BorderWidth properties.  |  [Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.") [BorderColor](BorderColor.md "The BorderColor property displays a border of the specified color around the area frame or entity. It is applicable only if the BorderType property is flat.")  
[BorderType](BorderType.md "The BorderType property is used to display a flat or grooved border around an area frame, grid, or the default entity widget.")  
[Border Width](BorderWidth.md "The BorderWidth widget property defines the line width \(in pixels\) of the border that is displayed around the widget if the Frame property is selected.")  
Command buttons in forms can now be rendered with a Windows 8 or 10 look and feel. New properties have been added that make it possible to display command buttons as flat buttons, and to control the size and color of the frame that delineates the button.  To define a flat button, set Representation to Uniface, and the new Frame Type property to Flat. |  [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.") [Frame Type](prpFrameType.md "Controls the appearance of the frame around the widget.")  
Layout management has been improved. The Attach property is now supported by entities and area frames, and labels can now move with their associated fields.  In other words, when a form is resized or split bars are moved, the entity, area frame, field and label are also resized. |  [Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.") [Split Bars](SPLIT_BARS.md "A split bar divides a form or widget horizontally or vertically, making it possible to resize the resulting panes by dragging the split bar.")  
It is now possible for labels to move with their associated fields when the field is repositioned by $paintedfieldproperties or as a result of a split bar being moved.  To enable this feature, set the Anchor property for labels in the usys.ini file. |  [Anchor](prpAnchor.md "Determines whether a label moves with its associated field when the field is repositioned.")  
By default, Uniface is now configured to use the standardized approach for compiling outputs and deploying applications. Uniface reads its own resources from archive files (UAR), and writes all compiled objects to the resources directory.  The classic deployment approach is still supported, but you need to explicitly configure your application for this. |  [Standardized Deployment](standardizedDeployment.md "In the standardized approach to application deployment, applications are packaged and deployed as Uniface archive files \(UARs\), each containing the components, descriptors, menus and other objects that need to be distributed together.") [Reconfigure Uniface for Classic Deployment](ReconfigureUnifaceToUseClassicResources.md "The Uniface Development Environment is installed to run in standardized deployment modeit reads its resources from Uniface archive files \(UAR\) and compiles output into standardized output directories. If necessary, it can be configured for classic deployment instead.")  
It is now possible to customize the title bar of the Uniface Development Environment to suit your own environment. To do so, set the logical IDFTITLE in the [LOGICALS] section of the idf.asn file. |  [[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.")  
Uniface can now return a technical name for selected widgets when queried by Microsoft Active Accessibility (MSAA) clients. This is useful for testing tools to enable automated tests. ![Note icon](../images/note_icon.gif)Note: Uniface currently supports this feature only for the Edit Box, Check Box, and Command Button. Although other widgets may return technical names, these are subject to change and Uniface does not support their use by testing tools. To enable this feature, set the initialization setting Accessibility=testmodein the application .ini file. When queried by the get_accName method provided by the MSAA IAccessible interface, Uniface returns a unique accessible name for the widget, such as ORDERNR.ORDER.WAREHOUSE.21.  By default, Uniface uses dots to separate the different parts of the name. Some MSAA clients cannot accept this separator and therefor create their own name, which may not be unique. In this case, you can use the AccessibleNameSeparator setting to specify an alternative separator. |  [Accessibility](Accessiblity.md "Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.") [AccessibleNameSeparator](AccessibleNameSeparator.md "Defines a string of characters that is used to identify parts of the MSAA accessible name for Uniface interface objects. By default, a dot is used as a name separator.")  
  
## Web and Mobile

Uniface's mobile web solution makes use of web technologies such as HTML, CSS, and JavaScript to provide a flexible user interface that can be used on multiple platforms. Uniface has introduced significant enhancements to dynamic server pages to support responsive web designs suitable for mobile platforms.

Table 2. What's New in 9.7.01: Web and Mobile Functionality Description |  More Information  
---|---  
You can now start developing enterprise mobile apps that can be deployed on multiple mobile platforms, including Android and Apple. In this release of Uniface, you can use dynamic server pages to develop the user interface of applications intended for use on mobile devices, and you can test them in a native app that also support access to device functionality.  |  [Developing Mobile Apps](aboutMobileCrossPlatform.md "Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices.")  
You can download the Uniface Previewer Android and iOS from Google Play Store and Apple App Store. The Previewer consists of a mobile web browser and interfaces to some native device functionality, such as the camera and geolocation. It enables you to preview and test DSPs on real devices without having to go through the deployment process.  |  [Uniface Previewer App](previewer.md "The Uniface Previewer is a downloadable app for Android and iOS that consists of a mobile web browser and interfaces to some native device functionality, such as the camera and geolocation. It enables you to preview and test your app on real devices without having to go through the deployment process.")  
Dynamic Server Pages support Uniface's Mobile App Layout framework, which maps HTML elements in a DSP layout to generic layout definitions for headers, footers, and content.  You can define multiple headers and footers, which enable the DSP to adhere to platform standards on the different devices, add standard controls such as Back and Close buttons, and so on.  The data-uniface-role is a custom attribute that is applied to an element in the HTML layout of a DSP to bind it to a definition in the Mobile App Layout framework.  |  [Mobile App Layout](mobileAppLayouts.md "Each mobile platform has its own user interface and interaction conventions, which affect the layout of a mobile application. The Mobile App Layout is a framework that maps HTML elements in a DSP layout to generic layout definitions.") [data-uniface-role](data_uniface_role.md "Layout property that defines an HTML element as a header, footer, or content in the page layout.")  
The following DSP widgets are now implemented as HTML5 controls instead of Dojo JavaScript widgets: 

  * EditBox
  * CommandButton
  * CheckBox
  * DatePicker
  * DropdownList
  * ListBox
  * Password
  * RadioGroup
  * TextArea

Depending on the browser, the HTML controls differ slightly in behavior and appearance from the Dojo JavaScript controls. 

  * The widget appearance depends on the browser and operating system. This is especially noticeable for the date picker widget, which looks completely different on Windows, Android, and iOS. 
  * Some browsers do not currently support all HTM5 controls. For example, the data picker is not supported by Microsoft Internet Exporer or Mozilla Firefox. In this case, the widget is rendered as a input text box.
  * When browser-side syntax checking is enabled, for HTML5 controls, an error message is displayed only if a bound error element is present in the layout (this must be manually added), or an OnSyntaxError web trigger has been defined. In JavaScript controls, a balloon with the error message is automatically displayed. 
  * In the graphical Server Page Layout Editor, many widgets are represented by an Input Element, even if they are defined as a check box, command button, or date picker. This is because these logical widgets are based on the same physical widget, with only the html:type property specifying a different value. The properties are only applied at run time, so it is not possible to distinguish between these widgets in the layout editor.
  * When copying fields into the layout, there is no longer a type="text" attribute in the bound HTML element. ![Note icon](../images/note_icon.gif)Note: When type="text" is present in the layout, the HTML5 Password widget will not mask the text. To use the HTML5 widget in a DSP that was created prior to Uniface 9.7, you need to remove this attribute from the layout.

![Note icon](../images/note_icon.gif)Note: Uniface continues to deliver the old JavaScript widgets. For existing applications, you may prefer to continue using these. To do so, edit the [webwidgets] section of the usys.ini file.  |  [Widgets for Dynamic Server Pages](dspWidgets.md "The Dynamic Server Page \(DSP\) features a rich set of widgets for presenting data in the browser.") [html:type](html_type.md "Sets the type attribute of the HTML input element that is bound to the widget. Any type supported by the HTML standard is allowed. If a browser does not support a given type, the text type is used.") [Change Widget Mappings for Dynamic Server Pages](changeDspWidgetImplementations.md "Prior to Uniface 9.7.01, many widgets for dynamic server pages were mapped to Dojo JavaScript widgets. By default, these DSP logical widgets are now mapped to HTML5 controls. However, Uniface continues to deliver the JavaScript widgets, and you may wish to continue using them.")  
Uniface introduces a new mechanism for customizing and displaying browser-side syntax error handling. Bound error elements can be inserted into web layouts to display syntax errors. You can customize error handing using the new OnSyntaxError web trigger.  |  [Syntax Checking in Dynamic Server Pages](Syntax_Checking_DSPs.md "Uniface always performs server-side syntax checks when data in a dynamic server page \(DSP\) is submitted. It is also possible to perform browser-side syntax checks, so that errors are flagged before incorrect data is submitted to the server.") [OnSyntaxError](OnSyntaxError.md "The OnSyntaxError web trigger is activated when a field syntax violation is detected in the browser. It can be used to customize or override the default syntax error handling.")  
At runtime, Uniface generates the HTML for the DSP web page based on definitions in the DSP. By default, references to the Uniface JavaScript and CSS files are inserted just before the closing tag of the header (</head>). This can be a problem if you need to inject custom JavaScript or CSS that has dependencies on the Uniface files. It is now possible to specify another location for injecting the Uniface files using placeholders inserted in the DSP layout.  |  [Controlling the Load Order of JavaScript and CSS](ControlLoadOrderofJSandCSS.md "It is possible to insert your own JavaScript and CSS into the HTML that Uniface generates for dynamic server pages.")  
When generating HTML for DSPs, Uniface automatically applies predefined classes to empty occurrences and entities, bound error elements, and mobile app layout definitions. These can be used to style the elements using CSS. 

  * -uent-empty-
  * -uocc-empty-
  * -uflderror-no-error-
  * -uflderror-in-error-
  * -ufld-highlight-error-
  * -uf-header
  * -uf-footer
  * -uf-content

|  Generating HTML class Attributes for Styling  
To make web applications more configurable for developers and deployers, new configuration files and settings have been introduced. |  Uniface 9.7: Changes in Configuration Settings  
Uniface now supports RESTful, or semantic URLs.  The format of URLs that Uniface can accept has been enhanced to support input parameters passed as path elements. For example:  instead of  The $webinfo function now has a channel called PATHINPUT which contains a Uniface list of path-based input parameters. |  [Uniface URL Format](semanticURLs.md "Uniface supports both semantic and non-semantic URLs.") [$webinfo: Data Channels](webinfo_InputOutput.md "The DATA, PATHINPUT, and INPUT, OUTPUT, channels of $webinfo carry the data requested or loaded into server pages.")  
It is now possible to select specific occurrences in Proc. Each occurrence has a Boolean property ($selected), that can be used to mark or clear an occurrence as selected, using $occhandle.  Each selected occurrence is added to the collection of selected occurrences, which can be addressed using $collhandle. The $selectedoccs attribute and $clearselection operation can be used to get and clear the collection. |  [Occurrences](occurrences.md "An occurrence is the runtime instance of an entity. Although the entity determines the fields an occurrence may have, and some of its default properties and behavior, each occurrence is unique and contains one set of the fields, whether they contain data or not.")  

The Uniface JavaScript API has been enhanced to support JavaScript promises, making it much easier to handle asynchronous activation of server-side and client-side code.  A promise is a placeholder for the return value of an operation that is called asynchronously. Promises make code more understandable because they do not required the server-side and client-side code to mutually call each other.  Both the activate and createInstance JavaScript API functions now return a Promise object. |  [Promises](promisesInJS.md "A promise is a placeholder for the return value of an operation that has been called asynchronously. It enables you to specify subsequent actions to be performed with that value when it is eventually received.") [activate()](jsUniface_activateDSPinstance.md "Asynchronously activates an operation on the current component instance, or the main instance.") [createInstance](jsUniface_createInstance.md "Asynchronously creates a DSP component instance and executes the specified operation \(if any\).")  
It is now possible to dynamically set the text of labels in dynamic server pages using the Uniface javaScript API. A new data object, uniface.Label, is provided. It is returned by Field.getLabel and Occurrence.getLabel, and provides the functions setValue and getValue. |  [uniface.Label](jsUniface_Label.md "The uniface.Label object provides access to selected properties of the label it represents. It is returned by the getLabel function of uniface.Occurrence and the uniface.Field objects.")  
You can set the URL to the WRD in JavaScript by means of the uniface.wrdurl member.  |  [wrdurl](jsUniface_wrdurl.md "Holds the URL for the Uniface Web Application Server \(WASV\).")  
  
## Database and Currency

Table 3. What's New in 9.7.01: Database and Currency Enhancements Description |  More Information  
---|---  
A new DBMS connector is available for PostgreSQL. |  [PostgreSQL](PGS.md)  
A new DBMS connector is available for SAP HANA.  |  [SAP HANA](HAN.md "The HAN database connector enables you to integrate SAP HANA databases with Uniface.")  
Uniface is now delivered with Apache Tomcat 8. |    
  
## Other Changes

Table 4. What's New in 9.7.01: Other Changes Description |  More Information  
---|---  
The location to which Uniface saves information in the registry has changed. Uniface now reads and stores information under its own Registry keys instead of Compuware registry keys. They are now located in HKEY_CURRENT_USER\Software\Uniface\Uniface 9\. ![Note icon](../images/note_icon.gif)Note: If you have defined your own logical printers, you will need to move these definitions to the new Registry keys. |  Uniface and the Registry [Migrate Logical Printers](migrateLogicalPrinters.md "As of Uniface 9.7, registry settings under the \[HKEY_CURRENT_USER\]\\Software\\Compuware are no longer used. If you have defined logical printers, the settings for these printers must be migrated to the new Registry key: \[HKEY_CURRENT_USER\]\\Software\\uniface.")  
The web output filter for Gomez Actual Experience XF has been removed from Uniface. However the mechanism to add your own web output filter plug-in remains unchanged.  |  [Creating a Web Output Filter Plug-in](CreatingWebOutputFilterPlugin.md "Uniface provides a generic mechanism that enables you to add your own JavaScript or HTML to web pages generated from DSPs and USPs.")  
An alternative key combination is available to represent the Gold key. Ctrl+Shift+F1 is a keyboard combination that can be used on laptops without a numeric keyboard or Mac keyboards, when Windows is running on a Mac. |  [Function Keys, Shortcuts, and Wildcards](defaultKeysEtc.md "You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions.")  
Uniface Flow is no longer delivered, so the Workflow workspace, Process Studio, and test environment have been removed from the Uniface Development Environment.  If you need to maintain Uniface Flow applications, you should continue to use the Uniface 9.6 Development Environment.  |    
  
## Other Documentation Updates

Table 5. Updates for Fixed Issues. 

This table lists documentation changes resulting from fixes for software and documentation issues that have not been included in previous release or patches. 

Issue Number |  Description  |  New/Changed Topics  
---|---|---  
30487 |  Fallback paths for logical printers have been documented.  |  [LogPrinter](LogPrinter.md "Specifies one or more logical printers for the application. Windows only.")  
  
**Changes in Other Versions**  

[What's New in Uniface 9.6.07](u9607WhatsNew.md "Uniface 9.6.07/MX06 features enhancements to the UHTTP component to support RESTful services.")

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.01](u96WhatsNew.md "Uniface 9.6 adds significant new functionality in the areas of GUI support, web applications, complex parameter support, and database and operating system support.")

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")