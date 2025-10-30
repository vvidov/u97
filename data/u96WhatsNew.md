[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.01

Uniface 9.6 adds significant new functionality in the areas of GUI support, web applications, complex parameter support, and database and operating system support.

New widgets and properties make it possible to create flexible and dynamic user interfaces for desktop applications. Database-based data paging and dynamic data scoping make it easier to build responsive web applications. New web service functionality makes it easier to handle complex parameters. 

  * GUI Enhancements
  * Web Enhancements
  * Database Connector and Other Enhancements
  * Documentation Updates for Fixed Issues

As of Uniface 9.6, Uniface View is no longer included in the Uniface installation and Windows CE deployment files are not included.

## GUI Enhancements

New widgets have been added for form components, and existing widgets have been enhanced.

Table 1. GUI Enhancements in Uniface 9.6.01  Description |  More Information  
---|---  
It is now possible to display popup forms. This makes it possible to create dynamic, modern user interface features, such as ribbons bars, enhanced tooltips, and web-like menus in client-server applications.  |  [Popup Forms](PopupForms.md "Popup forms are displayed as secondary windows that are anchored to a field, although their position is completely configurable. They can be used in situations where you want to display or gather a limited amount of data, for example, in a ribbon bar or super tooltip.") [Popup Window](PopupWindow.md "A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.")  
The new Form Container widget makes it possible to nest forms within forms. You can:

  * Dynamically display different forms within a parent form.
  * Display multiple instances of the same form within a parent form. 
  * Embed tabs within a parent form.
  * Display the same entity more than once in a form without the use of component subtypes. 

|  [Form Container](FormContainer.md "The form container is a field-level widget that contains a non-modal form.")  
The new HTML widget enables you to embed HTML 5 into a form component. You can:

  * Show rich text within an application, for example, help information.
  * Embed wed pages into a Uniface form, and have the Uniface application interact with them.
  * Execute Javascript functions inside an HTML widget, or call Uniface functions from JavaScript
  * Load HTML or a URL into the widget, without actually assigning or changing the value of the field.

|  [HTML Widget](HtmlWidget.md "The HTML widget renders HTML code \(including HTML, CSS, and JavaScript\) or a web page \(when the field value is a URL prefixed by an ampersand \(&).")  
The new TabEx widget provides a wealth of extra properties for controlling the look and feel of the widget and its tabs.  Although the basic tab widget (utab) is still available, you can easily switch your application to the new TabEx widget by assigning the new physical widget, utabex, to the existing logical widget:

     [widgets]
    ; TabEx=utabex   ; new Tab widget
    ; Tab=utab       ; old tab widget
    Tab=utabex       ; assign new implementation to existing name

The default appearance of the new tab widget follows Windows, so this switch does not affect the appearance and behavior of the tabs until you start customizing it. |  [TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")  
The Command Button widget has been substantially enhanced. If you change the Representation property to Uniface, you can:

  * Change the text colors of the button depending on the button state. (A button can be active, the field can have focus, or the mouse cursor can hover over the button.) 
  * Replace the button representation with an image.
  * Use different images depending on the button state. 

|  [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")  
Menu functionality has been enhanced to support colors and images in menus. By defining menu properties in the initialization file, it is possible to influence the appearance of the foreground, background, and current selection, and to display icons in front of menu text. |  [Menus and Toolbars](MenusAndToolbars.md "Menus and toolbars are organized groups of items that enable users to see and execute application commands.") [Menu Properties](MenuProperties.md "Menu properties enable you to control the appearance of menus using the font, colors, and images. They are applicable only for Windows applications and are defined by the menu logical in the \[application\] section of the application initialization file \(usys.ini\).")  
Panel functionality has also been enhanced, enabling you to define your own color scheme for toolbars and panels. Like menus, you can set properties in the initialization file to define the background colors to use for panels, and the colors to apply to buttons when they have focus or are locked. |  [Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")  
To add an image to the text in menu items, command buttons, and tab labels, and the ValRep lists of drop-down list and listbox widgets, you can define a list substring with the following format: {@Image | ^Glyph!} Text It is now possible to configure the size of this icon using the Label Image Size or Item Image Size property. For icons in tabs and command buttons, it is also possible to configure the alignment , in relation to the text using Label Image Alignment property. |  [Image Size](menuImgSize.md "Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value.") [Label Image Alignment](ImageLabelAlign.md "The Label Image Alignment property defines the position of the image relative to the label text, when the tab or button label specifies both an image and a text..")  
New window types are introduced to support the popup form, form container widget, and the tab widgets. The Window Type form property now allows the values Contained Form (which replaces Tab Page) or Popup Window. |  Window Type  
Uniface now supports Alpha channels for PNG files, with the result that the PNG transparency property is also supported. |  [Supported Image Formats](IMAGE_FILTERS.md "Uniface provides a wide range of filters that transparently support many image formats. Loading an image that has been stored in a supported format causes it to appear, whatever the runtime graphical environment.")  
Labels and edit boxes can inherit both foreground and background colors from their parent entity or form.  |  [Inherit Colors](InheritColors.md "Determines whether the background and foreground colors of the parent entity or form are inherited from a parent object.")  
  
## Web Enhancements

Enhancements have been made to improve client-side code execution, data paging, and web server security for Uniface web applications. Support for complex parameters for web services has also been improved.

Table 2. Web and Web Services Enhancements in Uniface 9.6.01 Description |  More Information  
---|---  
Dynamic server pages now support dynamic scope, which makes it possible to determine the scope of operations and triggers at runtime. DSP instances that are dynamically created can be included in the scope of an operation or a trigger. |  [Dynamic Scope](DynamicScoping.md "Dynamic scoping makes it possible to determine the scope of an operation or trigger when instance names are not known, and to store only DSPs that have been modified.")  
It is now possible to use the native pagination functionality provided by some databases, instead of having to implement your own data paging mechanism to replace stepped hitlists. The read statement has a new offset option that defines the number of records to be skipped before data reading starts. In combination with the maxhits and orderby options, it can be used to implement data paging in web applications. Currently, this is supported for Solid, Microsoft SQL Server, MySQL, and Oracle. |  [Data Paging in Web Applications](DataPaging.md "Data paging is a mechanism for grouping records retrieved from a database into discrete chunks \(data pages\), each one displaying a limited number of records. It limits the number of records fetched from the database, even when a large number of records match the query, thereby providing better performance.") [read](read_1.md "Fetch an occurrence of the hitlist.")  
It is now possible to dynamically control the appearance of occurrences in the DSP layout using $occproperties or the JavaScript API.  The JavaScript API has been extended with property manipulation functions on the uniface.Occurrence object: 

  * GetProperty and GetProperties
  * SetProperty and SetProperties
  * ClearProperty and ClearProperties
  * discard

|  [$occproperties](occproperties.md "Return or set the properties of an occurrence.") [uniface.Occurrence](jsUniface_Occurrence.md "The uniface.Occurrence object provides access to selected properties of the occurrence that it represents. It is returned by the getOccurrence function of the uniface.Entity object.")  
A CSS class selector can now be dynamically applied to, or removed from, a bound HTML element in the layout. The class:ClassName property enables you to change the styling of HTML elements that are bound to Uniface objects, without replacing the complete value of the class attribute. You can add or remove a class in the list, without affecting other classes. This is in contrast to the html:class property, which replaces the entire list of classes. |  [class:ClassName](dsp_class.md "The name of a class to be added to \(or removed from\) the list of classes specified by the class attribute of a bound HTML element at runtime.")  
By default, Tomcat is now installed with the Security Manager enabled. This ensures that it can be used for deploying Uniface web applications in a production environment. |  [Configuring the Tomcat SecurityManager](ConfiguringTomcatSecurityManager.md "By default, the Apache Tomcat web server delivered with Uniface is installed with the SecurityManager enabled, which protects the web server from untrusted applets running in the browser.")  
The WSDL import functionality for the U2.0 SOAP connector has been enhanced to provide extra support for complex web service parameters.  When a parameter contains complex data, Uniface defines that parameter as a string data type. The developer must provide the complex data as a well-formed XML string. To help in this task, the new /gen  switch generates items that can help with creating the complex structures that are frequently used as web service parameters. It generates an XML example that documents what is required for each complex parameter, and generates model entities, where possible. |  /gen Generating Complex Parameters for Web Services  
  
## Database Connector and Other Enhancements

Table 3. Other Changes in Uniface 9.6.01 Description |  More Information  
---|---  
The following new connector versions support the read offset option (for data paging):

  * SOL U4.0 for Solid 6.5
  * MSS U5.0 for Microsoft SQL Server 2012
  * MQL U3.0 for MySQL 5.5
  * ORA U7.0 for Oracle 11gr2

|  [read](read_1.md "Fetch an occurrence of the hitlist.") [Data Retrieval Support](DataRetrievalSupport.md "In response to read and selectdb Proc instructions, Uniface issues connector requests to select data into a hitlist and fetch it into the calling component. Special considerations and restrictions may apply for some databases.")  
The MSS U5.0 connector supports the MAX specifier for varchar, nvarchar and varbinary storage formats.  |  [Data Packing for Microsoft SQL Server](MSS_DATA_TYPES.md "Uniface packing codes are mapped to MS SQL storage formats \(data types\).")  
New SYB U5.x database connectors support the same select mechanism for hitlist management, which provides an alternative to the use of Sybase cursors.  The SYB U5.x connectors also support Unicode. |  [Sybase Cursors and Hitlist Management](SYB_LIMITS.md "The SYB connector uses Sybase read-only cursors to manage the Uniface hitlist. For each Uniface entity, one cursor is used for each hitlist \(select\) stored procedure, and an extra cursor is used for all other types of hitlist requests.") [Support for Unicode in the SYB Connector](SYB_UnicodeSupport.md "The Uniface SYB connector can support Unicode. By default, Unicode support is disabled.")  
Uniface can take advantage of extra memory on Windows systems that have 1 GB or more of physical memory available. |  [Increasing Virtual Memory on Windows](IncreasingVirtualMemoryOnWindows.md "Uniface can take advantage of extra memory on Windows systems that have 1 GB or more of physical memory available.")  
Uniface 9.6 provides native Windows 64-bit client support. However, the following functionality is not supported in the 64-bit installation.

  * HTML widget
  * Uniface Flow
  * SOP U1.0 SOAP connector

If you need any of these features, you should install the 32-bit version. |    
  
## Documentation Updates for Fixed Issues

For documentation updates on Uniface 9.6.01, see Uniface 9.6: Documentation Updates for Patches.

The Uniface Library for 9.6.01 includes documentation updates resulting from fixes of software and documentation issues, including all those fixed in patches on Uniface 9.5 through to patch E111. For more information, see [Uniface 9.5: Documentation Updates for Patches](u95docUpdatesForPatches.md "The Uniface Library for 9.6.01 includes documentation updates resulting from fixes of software and documentation issues, including those fixed in patches on Uniface 9.5 through to patch E111."). 

**Changes in Other Versions**  

[What's New in Uniface 9.6.07](u9607WhatsNew.md "Uniface 9.6.07/MX06 features enhancements to the UHTTP component to support RESTful services.")

[What's New in Uniface 9.6.06](u9606WhatsNew.md "Uniface 9.6.06 provides a number of enhancements, primarily for Struct and web functionality. It also consolidates all updates and bug fixes in patches since the 9.6.05 release.")

[What's New in Uniface 9.6.05](u9605WhatsNew.md "Uniface 9.6.05 provides currency enhancements and fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.04](u9604WhatsNew.md "Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")