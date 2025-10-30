[📋 Table of Contents](../toc.md)

---

# Uniface 9.3: Changes in Assignment Settings

A number of changes have been made to assignment files and sections. 

Table 1. New Assignment Settings and SectionsAssignment Setting or Section | Description  
---|---  
[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") | Identifies the locations of Uniface application resources in a deployed application. These are usually .uar files but can also be directory paths. Uniface applications use this section to locate all the objects they need.  
[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") | Identifies the location where the compilation process stores compiled objects. This location can also be used for other resouces that may be needed for testing and debugging.  
[$LISTING_LEVEL](LISTINGLEVEL.md "Produce compile listings of Proc modules.") |  Produces compile listings of Proc modules in components, menus, and global Proc. Also specifies the listing level.  
[$LISTING_LEVEL](LISTINGLEVEL.md "Produce compile listings of Proc modules.") | Specifies whether Uniface automatically scrolls to the field that has focus when the $prompt function is executed.   
[$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.")[$PROMPT_SCROLL](PROMPT_SCROLL.md "Enable or disable automatic scrolling for the $prompt Proc function.") | Specifies the search order of application resources.  
[$SYMBOL_TABLE](SYMBOLTABLE.md "Specifies whether symbol tables files and cross-reference data are generated during compilation.") | Specifies whether object references are generated during compilation, and where they are located.  
$RES | Logical path to the location of application resources  
$RSO | Logical path to the output location of compiled resources   
  
Table 2. Changed Assignment Settings and SectionsAssignment Setting or Section | Description  
---|---  
[[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.") | The [FILES] section is required only to locate non-standard Uniface resource files, such as HTML files. For classic deployment, or if $SEARCH_RESOURCES is set to resource_excluded, it can also be used to specify the standard location of components and files.   
[$SEARCH_DESCRIPTOR](SEARCH_DESCRIPTOR.md "Specify the search order for descriptors for classic deployment.") | Descriptors can now be stored in .uar files, rather than in ULANA.DICT, USYSANA.TEXT, and the URR. This setting is useful only if there is no [RESOURCES] section in the application assignment file, or if $SEARCH_RESOURCES is set to resource_excluded.   
[$SEARCH_OBJECT](SEARCH_OBJECT.md "Specify the order of searching for compiled objects in classic deployment.") | Compiled global objects, such as menus, messages, and glyphs, can now be stored in .uar files rather than in UOBJ.TEXT and uobj.dol. This setting is useful only if there is no [RESOURCES] section in the application assignment file, or if $SEARCH_RESOURCES is set to resource_excluded.  

**Related Information**  

Uniface 9.5: Changes in Assignment Settings

Uniface 9.4: Changes in Assignment Settings

[Uniface 9.2: Changes in Assignment Settings](u9201changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Assignment Settings](U9101AssignmentSettingsChanges.md "A number of changes have been made to assignment files and sections.")