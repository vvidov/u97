[📋 Table of Contents](../toc.md)

---

# Global Objects

A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.

Global objects are stored in libraries. They are not statically bound to components and startup shells. Instead, when executing a component that references a global object, Uniface locates the object in the appropriate library, and resolves the reference at runtime. This makes it possible to modify global objects without recompiling the components and startup shells that use them.

Table 1. Types of Global Objects  Global Object |  Purpose   
---|---  
Global Proc |  Proc modules that can be called by any Proc in the application.   
[Global Constants](globalConstants.md "Global constants are named expressions defined in a library. During compilation, Uniface inserts the value of the constant into any Proc code that references it.") |  Named constant values.   
Variables |  Typed variables that can be accessed by all Proc in the application.   
Messages and Help Texts |  Language-specific text that can be used in labels, help text, prompts, error messages, and so on.   
Menu Objects |  Language-specific definitions of menu bars, menus , and pop-up menus for desktop and Windows CE applications.   
Panels |  Toolbars containing buttons to execute structure editor functions and operations on the active form (desktop and Windows CE applications only).   
[Drag and Drop Formats](Format_1.md "Drag and drop formats are global objects that define drag and drop behavior, including the default action, pop-up menu, and icon that are available when performing drag and drop actions in the tree and picture widgets. They are not used for drag-and-drop widgets.") |  Language-specific definitions for the pop-up menu, icon, and default action for drag-and-drop actions in specific widgets.   
Glyphs |  Images stored in the repository that can be used as icons in command buttons, background images in forms, and so on. The glyph format is proprietary to Uniface. It is similar to a Microsoft Windows bitmap file (.bmp), but is independent of the operating system and the DBMS.   
[Device Translation Tables](Device_translation_tables_IS.md "Device translation tables handle output to screens and printers. They map Uniface logical functions onto device functions, making it possible for Uniface to support a wide variety of hardware platforms, including their output devices.") |  Output mapping definitions from Uniface output to printers, character-based (CHUI) screens, and data formats.   
Keyboard Translation Tables |  Input mapping definitions from device-specific user inputs (keyboards) to structure editor functions recognized by Uniface.   
  
Global objects can use other global objects. For example, a component or menu can call a global Proc entry that uses global variables and messages. 

For text-based global objects, such as messages, the containing library is language-specific. Uniface determines which message to display at runtime based the on information it has about the current environment. Both the library and the language can be set when the application is started using $variation and $language.

**Subtopics**

  * Global Objects Storage  
All Uniface object definitions, including those for global objects, are stored in the Repository. When compiled, they are stored as resource files in the location specified by the $RESOURCES_OUTPUT assignment setting. This location is then also used for testing and debugging components.
  * Search Order for Global Objects  
Uniface searches for global objects in libraries. The libraries and the order in which they are searched depend on the type of global object.

**Related Information**  

Global Proc

[Global Constants](globalConstants.md "Global constants are named expressions defined in a library. During compilation, Uniface inserts the value of the constant into any Proc code that references it.")

Variables