[📋 Table of Contents](../toc.md)

---

# Compiling Objects

When you compile objects (or analyze models), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository. 

If the assignment file includes a $RESOURCES_OUTPUT setting, the objects are stored as resource files in fixed object-specific subdirectories in the specified directory. Otherwise, components and startup shells are stored as files in the working directory, and global objects and descriptors are stored in the Repository. For more information, see [$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.") and [Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.").

Compilation messages and errors are displayed in the Message Frame, or they can be configured to write to a log file.

Setting Compile Options

You can set compile default and local compile options.

  * To set the default compile options, choose Utilities ► Preferences ► Component Editor.

  * To set local compile options, in the Component Editor, choose File ► Editor Setup

The options you set here are saved as local preferences. If you subsequently edit the default preferences , a message prompts you to copy these preferences or leave them as they were. 

In both cases, you can set the following options:

    * [Compress Component](COMPILE_AND_COMPRESS.md "Determine whether components are compressed during compilation.")
    * Test After Compile
    * Generate Proc Listing
    * Generate Info Messages

Compiling a Component or Menu in the Development Environment

  * Open the object in the appropriate editor, then choose File ► Compile.

For components, you can click the Compile icon in the Component Editor toolbar.  ![Compile component](../images/compile.gif)

When you compile a menu bar, all its associated menus and menu items are also compiled. 

  * Examine and resolve any compilation errors. 

If the Generate Info Messages preference is selected, the compiler writes information messages to the message frame. Choose View ► Message Frame to view the message frame. 

Analyzing an Application Model

When you analyze a model, Uniface checks that the entities and relationships are defined correctly and records the information in entity descriptors. To analyze an application model, do one of the following:

  * Open the model you want to analyze, click Entities, and choose FileAnalyze Model. 

  * Start Uniface with the /con command line switch, giving the name of the application model as a parameter. For more information, see /con (and /anm).

For example:`/con mymodel`

Compiling a DTD

To compile a DTD, do one of the following: 

  * In the DTD Editor, choose File ► Compile DTD.

  * Alternatively, use the command line switch /dtd to compile your DTDs. For more information, see /dtd.

Compiling Multiple Objects

  * Use the $ude ("compile") function in a component to automate compilation. For more information, see [$ude compile](ude_compile.md "Compile development objects in the Repository.").

  * Start Uniface with the appropriate command line switch.

Parameters and subswitches enable you to specify the objects to compile and to control the compilation options.

Switch |  Description  
---|---  
[/all](all.md "Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.") |  Compile global objects, signatures, components, entity operations, startup shells, and DTDs. It also compiles translation tables, global variables, global Procs, and language setups.  
[/app](app.md "Compile startup shells.") |  Compile startup shells.  
/con (and /anm) |  Analyze application models  
[/ceo](ceo.md "Compile entity collection operations and occurrence operations.") |  Compile entity operations  
/cpt |  Compile all component types  
/dev |  Compile device translation tables.  
/dtd |  Compile DTDs  
/esv |  Compile entity service components  
/frm |  Compile form components  
/gly |  Compile glyphs  
/lib |  Compile global Procs and variables in a library.  
/men |  Compile menu bars, menus, and menu items  
/mes |  Compile global messages, help texts, and language setups.  
/obj |  Compile global objects  
/pan |  Compile panel objects  
/rpt |  Compile report components  
/sig |  Compile component signatures  
/ssv |  Compile session service components  
/svc |  Compile service components  
/tra |  Compile keyboard translation tables  
/usp |  Compile server pages  

**Subtopics**

  * Generate Compilation Information  
During component compilation, information about the internal tables created by Uniface can be placed in the message frame, as can warnings and errors. 

**Related Information**  

Compilation Process