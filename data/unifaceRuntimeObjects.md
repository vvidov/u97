[📋 Table of Contents](../toc.md)

---

# Uniface Runtime Objects

Uniface runtime objects are the deployable application components and resources of a Uniface application. They can include executable components and startup shells, libraries of global objects, and component descriptors. 

Runtime objects are generated from development objects during compilation. For more information, see [Development Objects](developmentObjects.md "Development objects are application definitions for logical application units, such as components, fields, properties, messages, variables, and so on. During the build process, development objects are compiled into runtime objects and libraries, which can be packaged into archives for deployment.").

Runtime objects are packaged into Uniface archive files (.uar) and executed by the platform-specific runtime engine or Uniface Server.

## Example: Runtime Objects for a Web Application 

For example, the runtime objects for a web application could include: 

  * Dynamic Server Page components for displaying, creating, and modifying data.

  * Static Server Page components for presenting read-only data.

  * Service components for calculations, data access, or other data processing that doesn't require user input.

  * Library containing message texts.

  * Component and data descriptors so components can communicate with each other and with databases (via the Uniface Router, Uniface Server, and database drivers).

  * JavaScript and CSS files to provide in-browser processing and layout control.

## Example: Runtime Objects for a Desktop Application

The runtime objects for a desktop application can include:

  * Application shell for starting the application and executing application-level menus and processing

  * Form components for the user interface and local processing

  * Report components for printing data output

  * Service components for remote data processing

  * Libraries containing menus, messages, global Proc modules

  * Component and data descriptors 

## Runtime Components

Components are platform-independent executable files that have a file extension reflecting the component type: 

Table 1. Uniface Component Types  Component |  Runtime File Extension |  Purpose  
---|---|---  
[Dynamic Server Pages](DynamicServerPages.md "Dynamic Server Pages\(DSP\) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.") |  .dsp |  Browser-based user interface component for web and mobile applications. It enables users to view, create, and modify data. Data in the component can be partially and dynamically updated. Some processing can be done in the browser using JavaScript.  
[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.") |  .usp |  Browser-based user interface component for web applications. It only supports updates to the whole page, so it is less interactive than dynamic server pages.   
[Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.") |  .frm |  User interface component for a Windows or character-based application. It is executed locally as a modal or non-modal component and provides the user interface so users can view, create and change data.   
[Reports](reportComponents.md "Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.") |  .rpt |  Presentation component for a client/server application that is used only to print data. It can be run locally or remotely, but it has no user interface and cannot be used to update the database.   
[Services](serviceComponents.md "Service components are designed to handle most Uniface application processing. They usually group together those entities that are needed to support the processing of a business object, such as an order or a customer. For example, an order update service could combine entities used to update both customer and order entities.") |  .svc |  Business logic component that can be run locally or remotely to provide application processing that does not require user interaction.  
[Session Services](sessionServiceComponents.md "Session Service components define task-specific behavior for components in the presentation tier. For example, a user enters information to update a customer using a form component, but the session service actually performs the data update.") |  .ssv |  Business logic component that provides task-specific processing, such as complex calculations or database I/O for multiple entities (database tables).  
[Entity Services](entityServiceComponents.md "Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database.") |  .esv |  Business logic component for handling data I/O for a single entity (database table).  
[Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.") |  .aps |  Main executable component of a desktop or mobile application, or customized Uniface Server.  
  
## Libraries and Global Objects

Libraries hold collections of objects that are used globally across the application. Some global objects, such as messages, are language-specific. This makes it possible to conditionally switch the language of the application if it is required to run in different locales.

Table 2. Types of Global Objects  Global Object |  Purpose   
---|---  
[Global Proc](GlobalProcScript.md "Global Proc modules provide common functionality that can be invoked from any application component at runtime.") |  Proc modules that can be called by any Proc in the application.   
[Global Constants](globalConstants.md "Global constants are named expressions defined in a library. During compilation, Uniface inserts the value of the constant into any Proc code that references it.") |  Named constant values.   
Variables |  Typed variables that can be accessed by all Proc in the application.   
[Messages and Help Texts](messages_and_help_texts.md "Messages and help texts are language-specific objects that define text to be displayed to the user. They can be anything from a small message or label to a large block of text.") |  Language-specific text that can be used in labels, help text, prompts, error messages, and so on.   
[Menu Objects](MENUS_AND_MENU_BARS.md "Uniface provides several types of menu objects to construct menusthe menu bar, drop-down menu, and pop-up menu. Each type of menu contains menu items, which reference another menu or perform an action. Menu items can have icons preceding the menu text, and keyboard shortcuts for fast access.") |  Language-specific definitions of menu bars, menus , and pop-up menus for desktop and Windows CE applications.   
[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.") |  Toolbars containing buttons to execute structure editor functions and operations on the active form (desktop and Windows CE applications only).   
[Drag and Drop Formats](Format_1.md "Drag and drop formats are global objects that define drag and drop behavior, including the default action, pop-up menu, and icon that are available when performing drag and drop actions in the tree and picture widgets. They are not used for drag-and-drop widgets.") |  Language-specific definitions for the pop-up menu, icon, and default action for drag-and-drop actions in specific widgets.   
[Glyphs](GLYPH_OVERVIEW.md "Glyphs are images in a Uniface-proprietary format, which can be used as icons in command buttons, background images in forms, and so on.") |  Images stored in the repository that can be used as icons in command buttons, background images in forms, and so on. The glyph format is proprietary to Uniface. It is similar to a Microsoft Windows bitmap file (.bmp), but is independent of the operating system and the DBMS.   
[Device Translation Tables](Device_translation_tables_IS.md "Device translation tables handle output to screens and printers. They map Uniface logical functions onto device functions, making it possible for Uniface to support a wide variety of hardware platforms, including their output devices.") |  Output mapping definitions from Uniface output to printers, character-based (CHUI) screens, and data formats.   
[Keyboard Translation Tables](Keyboard_translation_tables_IS.md "A keyboard translation table maps a sequence of input codes received from a keyboard or database to logical function codes and characters recognized by Uniface.") |  Input mapping definitions from device-specific user inputs (keyboards) to structure editor functions recognized by Uniface.   

**Related Information**  

[Global Objects](globalObjects.md "A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.")