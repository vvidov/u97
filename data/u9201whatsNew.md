[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.2

Uniface 9.2 features support for mobile applications, enhanced Web services support, and integration. Uniface provides built-in migration functionality when importing an existing Uniface 8 or 9.1 application into Uniface 9.2.

Table 1. New and Changed Functionality in Uniface 9.2 Functionality |  Description |  More Information  
---|---|---  
Uniface Mobile Applications |  Uniface now supports applications on mobile devices that support Windows CE 5. Supported databases include DB Anywhere, Oracle Lite, and EDB.  |  Developing for Windows CETheme: Mobile Applications  
Enhanced Web Services |  Uniface now supports Web services call-in and call-out for both Windows and Unix. Web services support has been enhanced to handle the more commonly used document format rather than the RPC format. |  Web Services  
Installation |  The default database for Uniface is automatically started as a service.  |  [Start the Uniface Development Environment](Start_the_UNIFACE_Development_Environment.md)  
Enhanced Diagram Editor |  The Diagram Editor can now show fields and keys for each entity. You can also select the entities to include in the diagram, so each diagram for a model can show a subset of entities.  |  [Diagram Editor](DiagramEditor.md "The Diagram Editor enables you to create and view diagrams of your application model and edit the model objects displayed in the diagram. You can create multiple diagrams for each model, and display supertype and subtype entities, component subtypes, one-to-many relationships, and inheritance relationships in each diagram. You can specify which entities you want to display in each diagram and whether to display fields, keys, and relationships.")  
Unicode improvements |  On Oracle and Solid, the full Unicode character set is now supported in the sql Proc statement, SQL Workbench, and error messages. |  [Restrictions on Use of Unicode and Installable Character Sets](Allowed_Character_Sets.md "Although Uniface supports Unicode and the installable character sets, there are restrictions in using them.")  
Widget enhancements |  Uniface widgets can now use any system mouse cursor. In addition, all widgets (except the tree widget) can now have tool tips, which can be set dynamically in Proc.  The properties that define the cursor and tool tip can be set in the widget properties dialog and in Proc. |  [Mouse Pointer](Cursor.md "The Mouse Pointer \(Cursor\) widget property specifies the image to be used on mouse roll-over.") [Tool Tip Text](ToolTipText.md "The Tool Tip Text property specifies the text to be displayed when the cursor hovers over the widget.")  
The Tab widget has additional properties, Tab Position and Style that can set the position of the tabs and Windows mobile display style.  |  [Tab](Tab.md "The tab widget is a field-level widget that acts as a container for other forms, in which each tab contains a non-modal form \(contained form\) that, when activated, overlays the previous contained form.")  
The History window property has been replaced by Keep Layout State and Layout State Storage property. Components that have the History property set are automatically migrated to the new properties. |  [Keep Layout State](KeepLayout.md "Controls whether layout information is kept. Values are True \(default\) or False.") [Layout State Storage](LayoutStorage.md "Determines how the layout state for forms and grid widgets is stored. Valid values are PROCESS, COMPONENT, or INSTANCE.") [Migrate Component Window Properties](migrateComponentWindowProperties.md "Migrate the HISTORY property to new properties that provide better control over how layout information is stored.")  
Uniface Router |  Uniface Router is automatically restarted if it crashes.  |  Uniface Router  
TCP Connector |  The TCP connector has been enhanced to support wireless connectivity. |  [TCP/IP and IPv6 Connector](TCP_IPv6.md "The TCP connector provides network connectivity via the TCP/IP protocol. It handles unsecured TCP/IP and IPv6 connections.")  
SOAP Call-out Connector |  A new U2.0 connector is delivered to support WS-I Basic Profile 1.0 Compliant binding styles. The older U1.0 connector, that supports only the RPC/Encoded binding style, is still available. |  WSDL [Call-Out from Uniface to a Web Service](Call_out_from_UNIFACE_to_a_Web_service_1.md "A Uniface application can call a Web service via the Uniface SOAP connector.")  
New DBMS Connectors |  Uniface now supports DB2 Everyplace, Oracle Lite, and EDB databases for use in mobile applications. |  [DB2 Everyplace](DB2_Everyplace.md "The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.") [EDB](EDB_intro.md "EDB \(Embedded Database\) databases are native to Windows Mobile 5.0 and higher. Most Windows Mobile applications such as Contacts and Calendar store their data in EDB databases.") [Oracle Lite](ORL_Intro.md "The ORL \(1.0\) connector enables you to integrate Oracle Lite databases with Uniface.")  
Memory Management |  The way in which Uniface handles USM memory has been changed. Formerly, Uniface never freed up USM memory. Now it does so when there is more than the minimum unused memory available. This amount is configurable using the $MEMORY setting. |  [$MEMORY](MEMORY.md "Control memory allocation for Uniface application.")  
Automatic Field Lists |  Segmented string fields (packing codes SC and SU) that are not needed for a component to function properly, are now excluded from automatic field lists. This can result in a significant performance improvement.  |  [Field Lists](FIELD_LISTS.md "A field list is a component entity property that determines how Uniface manages the fields when retrieving occurrences into the component. The field list includes not only the fields that are part of the component data structure, but also other fields that may be required, for example, because they are referenced in Proc code or part of a key.") [Segmented Fields: String Packing Codes (SC and SU)](Segmented_string_packing_codes_SC_and_SU.md "Segmented fields provide an alternative storage method for large amounts of data that would be impractical to store in a normal database column. Large data objects can include audio- and video clips, or objects that functionally belong to other applications but are under the control of Uniface. Such objects are referred to as Binary Large Objects \(BLOBs\).")  
Solid |  Uniface now uses named pipes instead of shared memory for Solid.  |    
Documentation Enhancements |  The documentation on deployment and printing has been rewritten. |    
| |   
  
**Subtopics**

  * [Uniface 9.2: Changes in Proc](u9201changesInProc.md)  
New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated.
  * [Uniface 9.2: Changes in Command Line Switches](u9201changesInCommandLineSwitches.md)  
Changes have been made to the functionality of some command line switches and subswitches
  * [Uniface 9.2: Changes in Assignment Settings](u9201changesInAssignments.md)  
A number of changes have been made to assignment files and sections.

**Changes in Other Versions**  

What's New in Uniface 9.6.06

What's New in Uniface 9.6.05

What's New in Uniface 9.6.04

What's New in Uniface 9.6.03

What's New in Uniface 9.6.02

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.3

[What's New in Uniface 9.1](U9101whatsNew.md "Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.")