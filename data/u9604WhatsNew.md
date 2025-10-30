[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.6.04

Uniface 9.6.04 provides enhancements in the areas of Structs, Windows GUI, web, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches. 

Table 1. What's New in 9.6.04  Description |  More Information  
---|---  
Struct Enhancements  
The Struct functionality has been extended to support conversion to and from JSON streams. Two new Proc statements have been addedstructToJson and jsonToStruct |  [Structs for JSON Data](structsForJson.md "You can use the jsonToStruct and structToJson Proc statements to convert complex data from and to JSON.") [structToJson](structToJson.md "Convert a Struct to a JSON text, as an object or an array.") [jsonToStruct](jsonToStruct.md "Convert a JSON text to a Struct.")  
The filedump and lfiledump have been enhanced with a /nobom qualifier so that Unicode files can be written without a Unicode byte order mark (BOM) |  [filedump](filedump.md "Copy the contents of the source object to the specified file.") and [lfiledump](lfiledump.md "Copy the contents of the source object to the specified file on the local file system, ignoring file redirections that might occur in the assignment file.")  
Windows GUI Enhancements  
The Edit Box widget now supports incremental searching by means of an onEdit extended trigger that can be used to respond to user input as the user enters data.  ![Note icon](../images/note_icon.gif)Note: There is no placeholder definition placed in the Extended Triggers trigger. You must manually define and implement this trigger. The trigger is enabled only if the OnEdit widget property is set to True. The EditDelay property can be used to apply a delay of 200 milliseconds after the user stops entering data. This reduces the frequency of firing the onEdit trigger to improve performance when retrieving data. |  [onEdit](onEdit2.md "Extended trigger for handling changes to the content of an edit box as the user types, when the OnEdit widget property is True. The onEdit trigger is typically used to implement incremental search functionality, in which the retrieved results change as the user enters a search profile") trigger  [OnEdit](enableOnEdit.md "Determines whether the OnEdit extended trigger is fired for this widget. By default, it is False.") and [EditDelay](editDelay.md "Determines whether the onEdit extended trigger is fired after a delay of 200 milliseconds, or after every change the user makes to the value of the edit box. By default, it is True which applies a delay.") properties  
The TabEx widget now supports a customizable tab button that executes an extended trigger, onTabButton, when clicked. You can use this to implement a Close button (for example) on each tab.  The following properties are added:

  * TabButtondetermines whether a tab button is added to the tabs
  * TabButtonImgspecifies an image for the tab button 
  * TabButtonImgHoverspecifies an image when the mouse cursor hovers over the tab button

|  [TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.") [onTabButton](onTabButton.md "The onTabButton extended trigger is used to implement the processing that should occur when a user clicks the tab button, if present, in the active tab of the TabEx widget.")  
The behavior of the Auto Close property has been changed to enable a cascading chain of popup forms, in which one popup form can activate another. This can be used to create a type of context menu.  In this case, when Auto Close is set to True, the parent does not close when the child popup form gets focus. However when a popup form that is higher in the chain gets focus, all popup windows below the form with focus are closed. |  [Popup Window](PopupWindow.md "A popup window displays a form in a secondary window that is anchored to a field. The position of the popup window is configurable, so that it can be displayed outside or inside the boundaries of its parent field.") [Auto Close](AutoClose.md "Property of a popup form instance that determines what happens when it loses input focus. It may be automatically closed and the Quit or Accept trigger fired, or it may stay open and be explicitly closed.")  
The BackColorSelect, ForeColorSelect, and BackcolorFill properties are now supported by the Drop-Down List, List Box, and Color List widgets. |  [Active Background Color](ColorSelect.md "The Active Background Color \(BackColorSelect\) property defines the background color of a tab, menu item, or panel button when it has been selected.") [Active Foreground Color](ForecolorSelect.md "The Active Foreground Color \(ForecolorSelect\) property defines the color of the label text when the button, tab, or menu item is selected.") [Gradient Fill Style](BackcolorFill.md "The Gradient Fill Style \(BackColorFill\) property determines whether the background color is solid, or graduated from light to dark.")  
Web Enhancements  
The JavaScript API has been enhanced to simplify code when addressing the main component instance. The uniface object now supports the functions getEntity, getEntities, and activate. |  [uniface](jsUniface.md "The uniface object enables you to obtain information about DSP instances.")  
Database and Currency Enhancements  
The sql Proc statement has been enhanced with an extra switch, /data, which returns data in $result as a nested Uniface list. This makes it easier to post-process the data using standard Uniface list processing functions. An optional /fieldname subswitch, enables you to include a header of field names in the returned data. These switches are available only for solidDB, Oracle, Microsoft SQL Server, MySQL, and DB2. |  [sql](sql.md "Pass a DML statement to the specified DBMS path.")  
Uniface reintroduces support for mobile application development. |  Developing for Windows CE  
The MSS U5.0 connector for Microsoft SQL Server is now available on Linux. It provides the same server-side functionality as on Windows. However, it cannot support SQL Native Client features, such as snapshot Isolation and multiple active result sets (MARS), because the Microsoft ODBC driver on Linux does not support SQL Server Native Client. |  [Environment Considerations for Microsoft SQL Server](MSS_NETWORK_CONSID.md "The MSS connector makes use of ODBC to connect to Microsoft SQL Server, and requires the correct the ODBC Driver for SQL Server or the SQL Server Native Client version to be installed on the client machine.")  
The U4.0 DB2 connector is now available for Windows and Unix. This connector supports the offset option on the read statement, but to make used of it on Windows and Unix, you need to configure the DB2 server to support the LIMIT and OFFSET SQL keywords. |  [Data Retrieval on DB2](DB2U_DATA_RET_CONSID.md)  
  
## Other Documentation Updates

The documentation has also been updated as a result of fixes for following software and documentation issues: 

  * 30488

For more information, see Uniface 9.6: Documentation Updates for Patches.

**Changes in Other Versions**  

What's New in Uniface 9.6.07

What's New in Uniface 9.6.06

What's New in Uniface 9.6.05

[What's New in Uniface 9.6.03](u9603WhatsNew.md "Uniface 9.6.03 provides enhancements in the areas of GUI, static server pages, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

[What's New in Uniface 9.6.02](u9602WhatsNew.md "Uniface 9.6.02 provides enhancements in the areas of GUI, web applications, Structs, and currency. It also fixes a number of software and documentation issues that have not been included in previous patches.")

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.2](u9201whatsNew.md "Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.")

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")