[📋 Table of Contents](../toc.md)

---

# What's New in Uniface 9.1

Uniface 9 features enhanced Web application development, more flexible form layout, Unicode support, extended XML support, new widgets, and functionality changes that support these initiatives. Uniface provides built-in migration functionality when importing an existing Uniface 8 application into Uniface 9.

Table 1. New and Changed Functionality in Uniface 9.1 Functionality |  Description |  More Information  
---|---|---  
Unicode support |  Uniface is now Unicode-enabled, so you can create fully international applications.  |  [Developing International Applications](Developing_International_Applications.md "Uniface supports Unicode and many other character sets, which makes it possible to develop international applications in different languages. It also enables you to take locale into account when displaying, sorting, and manipulating data, and to adjust times to the client time zone.")  
Enhanced Web development |  Uniface applications for the Web are now based on XHTML rather than HTML, making them more extensible and portable. The functionality of the UComposer is now integrated into the Server Page Editor, making it possible to edit and save the data structure and layout of server pages in the Uniface Development Environment, instead of generating and maintaining external HTML skeleton files.  |  [Uniface 9.1: Changes in Web Development](U9101WebDevelopmentChanges.md "Uniface 9 introduces greatly enhanced Web development, which results in many changes in the way Uniface supports and stores Web application definitions.")  
Diagram Editor |  It is now possible to create and edit multiple diagrams for each application model, which can display supertype and subtype entities, one-to-many relationships, and inheritance relationships.  |  [Diagram Editor](DiagramEditor.md "The Diagram Editor enables you to create and view diagrams of your application model and edit the model objects displayed in the diagram. You can create multiple diagrams for each model, and display supertype and subtype entities, component subtypes, one-to-many relationships, and inheritance relationships in each diagram. You can specify which entities you want to display in each diagram and whether to display fields, keys, and relationships.")  
Dynamic form layout |  It is now possible to determine the layout of fields on forms in Proc using $paintedfieldproperties. Although you define the data structure and initial form layout in the Form Editor, you can modify form layout by changing the new position and size properties of fields. Thus, the layout is no longer restricted to a frames-in-frames approach.  |  [Changing Form Layout Dynamically](definingFormLayoutInProc.md "For form components, you can override the layout as defined in the Form Layout Editor using the $paintedfieldproperties Proc function. At runtime, the form displays the fields using the position and size coordinates and optional Z-order specified with this function.")  
Dynamic menus |  Menus can be dynamically built using Proc code. A new type of menu item serves as a placeholder for dynamic content added by the new $inlinemenu Proc function.  |  [Dynamic Menu Items](dynamicMenus.md "Dynamic menus contain one or more menu items that are generated at runtime, and inserted in a predetermined location of a drop-down or popup menu. They can be used, for example, to display and open recently accessed objects, list and switch between currently open windows, or provide a pop-up menu that is related to the value of a field.")  
Enhanced color handling |  Color handling has been extended with your choice of RGB colors, MS Windows colors, or Web colors (conforming to the W3C standard), enabling visual integration into the Windows desktop appearance and improved customization for end users, if required. You can add color customization functionality for application end users using the new Color List and Color Box widgets, or use the colorbox Proc statement to launch the Microsoft Windows Color dialog box from within the application.  |  [Color Handling](colorHandling.md "The objects that make up an application's user interface have color properties that determine foreground and background colors. These properties can be set in the Uniface Development Environment when defining each object, but they can also be set dynamically using Proc. Depending on the property, you can specify an object's color as a system color name, Web color name, or RGB value \(expressed as decimal or hexidecimal values\).")  
New widgets and enhancements |  In addition to the Color List and Color Box widgets, the following widgets have been added: Rich Edit Box, Month Calendar,Output Box , and Progress Bar.  The Grid widget has been enhanced to allow dynamic changes to the cell widget types, field-based color, spin button and drop-down widgets. In addition, many existing Uniface widgets have additional properties.  |  [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.") [Color List](ColorList.md "The color list widget displays a list of system or Web colors for selection.") [Month Calendar](monthCalendar.md "The calendar widget displays a month calendar to enable the user to select a date.") [Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.") [Output Box](outputBox.md "The Output Box widget displays streaming text data. The data may come from a specified Output Channel, or be explicitly added. By default, it does not listen to any channel.") [Progress Bar](progressBar.md "The progress bar widget shows the progress of a lengthy operation.") [Rich Edit Box](RichEditBox.md "The rich edit box widget that enables you to edit and store rich text, including font and color attributes, as RTF.")  
Extended support for background colors and background images |  It is now possible to set default background colors and images for startup shells, form component windows, and entities, and to set these properties in Proc. A new Background Image (backimage) property is available for form windows, startup shell windows, and entities. It is a dynamic property that replaces the static image property.  |  [Controlling the Appearance of an Application](ApplicationAppearance.md "For most users, the user experience is dominated by the user interface and the ease with which they can accomplish their tasks. The application appearance includes the colors, images, widgets, and fonts. The ease of use is determined by the application design as a whole, the controls, navigation, menus, toolbars, and messages, and the sequencing of forms and events.")  
Import and export enhancements |  In Uniface 9, data is exported only as XML 1.0 compliant data, and optionally compressed into .zip files. The TRX format is supported only for import.  New Proc instructions have been added to enable import, export, and data conversion from Proc, and local file management Proc instructions have been enhanced to support zipped files.  |  [$ude](ude.md "Perform actions on Repository data, including compiling, exporting, importing, and converting.") [entitycopy](entitycopy.md "Copy data from one DBMS or file to another.")  
Zip support |  Uniface now supports zip archives in all file system I/O, including import and export, and file management Proc. This allows you to access files in zip archives using regular file I/O instructions, including file redirections in your assignment file.  |  Zip Files [Proc for File System Management](procForLocalFileSystems.md "Uniface provides Proc statements and functions for managing local files and directories")  
Enhanced file management |  New Proc statements and function have been added that support creating, moving, renaming and deleting files, taking redirections in the assignment file into account.  |  [Proc for File System Management](procForLocalFileSystems.md "Uniface provides Proc statements and functions for managing local files and directories")  
XML Component APIs |  Uniface now provides internal components that can be used to read and write XML in Proc. Use UXMLWRITER to generate a XML file or data stream. Use UXMLREADER to parse an existing XML file or data stream.  |  [Procedural XML Handling](ProceduralXMLHandling.md "Handling XML procedurally is much more flexible than Uniface's default approach. It enables you to write, read, and parse any XML data in streams and files. You can manipulate XML using Structs, or you can implement your own XML handler using the APIs provided by Uniface.")  
Component text |  Component text is migrated to a Uniface 9 Label widget (unattached), with the attributes FormText=True, Font=FormText, and Transparency=True. Pieces of Uniface 8 component text that are directly adjacent horizontally (that is, without any intervening spaces) are converted to a single Uniface 9 Label. In character mode (CHUI), setting Transparency=True has no effect. To appear transparent, the background color of the label must be set to the background color of the parent widget or entity.  |  [Label](Label.md "A label object displays text on a component.")  
Typed component templates |  Component templates are typed in Uniface 9, so each component type (form, report, and so on) has a corresponding component template. In Uniface 8, component templates are not typed, meaning that a specific template can be used potentially by several component types. Component templates are automatically migrated to typed component templates based on the components that use it. |  [Component Templates](componentTemplates.md "A component template is a named collection of definitions for a specific type of component. For example, a service component template contains only the definitions appropriate to services.")  
Enriched String data type |  The String data type has been enriched to support the same syntax definition as Special String. The Special String data type is no longer available and there are new field syntax properties and shorthand codes.  |  [Uniface 9.1: Changes in Default Behavior of String Data Type](U9101StringDataTypeChanges.md "The Special String data type for fields is discontinued in Uniface 9.1 because the String data type now offers the functionality of both Uniface 8 Strings and Special Strings. The default behavior of a Uniface 9 string field is different from that of a Uniface 8 string, so it is possible that your application might behave differently.")  
Meta Dictionary |  The Uniface Meta Dictionary has been changed to add a new UDIAGRAM for the model diagrams, enable Unicode on Repository fields used for filenames, and change Special String fields have been changed to String.  For those String fields used for Unicode, the packing code has been changed from C to W, and they are located in the variable-length part of the entity definition. |   
Registry entry |  For Uniface 9, the location in the Microsoft Windows registry of the history settings for layout management has changed. Since 9.7.01, it is HKEY_CURRENT_USER\Software\Uniface\Uniface 9\. If you do not want to lose your Uniface 8 layout settings, copy the USYS8 registry settings to this location. |   
Widget size |  The size of the widgets in Uniface 9 may vary slightly from their size in Uniface 8. For example, the list box is slightly larger. This is because the Unicode-enabled Windows control used to represent the widget is accurately calculated. The non-Unicode control used in Uniface 8 was not.  |   
  
## Deprecated, Replaced, or Removed Functionality 

  * Application distribution using distribution lists is no longer supported. You can distribute and deploy applications using deployment archives.

  * Cross-reference facility as implemented in earlier Uniface versions is not supported. 

![Note icon](../images/note_icon.gif)Note: Uniface 9.3 introduces a new implementation of this functionality.

**Subtopics**

  * [Uniface 9.1: Changes in Web Development](U9101WebDevelopmentChanges.md)  
Uniface 9 introduces greatly enhanced Web development, which results in many changes in the way Uniface supports and stores Web application definitions.
  * [Uniface 9.1: Changes in Default Behavior of String Data Type](U9101StringDataTypeChanges.md)  
The Special String data type for fields is discontinued in Uniface 9.1 because the String data type now offers the functionality of both Uniface 8 Strings and Special Strings. The default behavior of a Uniface 9 string field is different from that of a Uniface 8 string, so it is possible that your application might behave differently.
  * [Uniface 9.1: Changes in Proc](ChangesInProc9101.md)  
New Proc instructions have been added, existing Proc has been enhanced, and some Proc has been deprecated. 
  * [Uniface 9.1: Deprecated Proc](DeprecatedProc9101.md)  
Proc instructions that Uniface intends to discontinue are labeled _Deprecated_. Deprecated Proc is still supported, but the level of support depends on the reason it is deprecated. Proc can be deprecated if it is based on an _obsolete concept_ or uses _old syntax_. 
  * [Uniface 9.1: Changes in Assignment Settings](U9101AssignmentSettingsChanges.md)  
A number of changes have been made to assignment files and sections.
  * [Uniface 9.1: Changes in Initialization Settings](U9101InitializationSettingsChanges.md)  
A number of changes have been made to initialization settings.
  * [Uniface 9.1: Changes in Command Line Switches](U9101CommandLineSwitchChanges.md)  
Changes have been made to the functionality of some command line switches and subswitches

**Changes in Other Versions**  

What's New in Uniface 9.6.06

What's New in Uniface 9.6.05

What's New in Uniface 9.6.04

What's New in Uniface 9.6.03

What's New in Uniface 9.6.02

What's New in Uniface 9.6.01

What's New in Uniface 9.5

What's New in Uniface 9.4

What's New in Uniface 9.2

What's New in Uniface 9.3