[📋 Table of Contents](../toc.md)

---

# Uniface Start Page

The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications. 

The Start Page provides quick access to the most commonly-used editors for developing each type of application, and to your own shortcuts to specific development objects. 

The editors listed in the middle panel depend on the type of application selected. To set the application type to be used when starting the Development Environment, choose Utilities ► Preferences ► Presentation and select an option under Start Page. For more information, see [Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.").

Once you have started creating objects, you can add shortcuts. For more information, see Working with Shortcuts.

![Tip icon](../images/tip_icon.jpg)Tip: Tutorials can help you get started with using the Uniface Development Environment to develop applications. For more information, see Tutorials.

## Editors

All editors are also accessible from the Editors menu, which also provides access to editors for creating specialized services, libraries, global objects, and templates.

Table 1. Editors Available from the Start Page |  Icon  |  Editor |  More Information  
---|---|---|---  
![App Tools](../images/AppToolNav.png)|  ![Model icon](../images/icModel.png) |  Model Editor |  [Modeling Applications](modelingApplications_Intro.md "During application modeling, you capture the data structure, business rules, and default behavior of the application in an application model. The definitions in the application model are reused and inherited by component definitions, although these can override inherited definitions and provide component-specific behavior and characteristics. Templates improve productivity and enforce consistency when defining models.")  
![Application Startup Shell icon](../images/icAps.png) |  Startup Shell |  [Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")  
![Dynamic Server Page icon](../images/icDsp.png) |  Dynamic Server Page Editor |  [Dynamic Server Pages](DynamicServerPages.md "Dynamic Server Pages\(DSP\) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.")  
![Static Server Page icon](../images/icUsp.png) |  Static Server Page Editor |  [Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")  
![Service icon](../images/icService.png) |  Service Editor |  [Services](serviceComponents.md "Service components are designed to handle most Uniface application processing. They usually group together those entities that are needed to support the processing of a business object, such as an order or a customer. For example, an order update service could combine entities used to update both customer and order entities.")  
![Form icon](../images/icForm.png) |  Form Editor |  [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")  
![Report icon](../images/icReport.png) |  Report Editor |  [Reports](reportComponents.md "Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.")  
![Assembly Workbench](../images/icAssembly.png) |  Component Integration Editor |  [Component Integration Editor](Component_Integration_Editor.md "The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform.")  
![Signature icon](../images/icSignature.png) |  Signature Editor |  Define Signature  
  
## Menus

Options available on the menus depend on the current context (that is, the editor and development object that have focus).

  * Fileopen, close, save, or compile the current object, or create a shortcut.

  * Editcreate a new object, duplicate or delete the current object, or cut, copy, and paste content, or perform other actions that are specific to the object.

  * Viewdisplay the message frame (after analyzing a model or compiling an object), or display other information that is specific to the current object or editor.

  * Editorsopen the editor for a development object, library, or template

  * Go toopen a tool or dialog box that is specific to the current object. 

From the Start Page, this menu provides access to administration tools that enable you to perform a global search, create an Uniface archive file, load database definitions into a model, or migrate data from a previous Uniface version.

  * Utilitiesaccess utilities that enable you to export and import object definitions, set preferences, edit SQL, convert data, and prepare for deployment.

  * Helpget help about the current context, and access more information in the Uniface Library.

In addition, a Setup menu is available by clicking the Uniface icon in the title bar. It enables you to make definitions that are specific to your Uniface installation, such as the colors in the USYS color palette, the default printer setup, and so on. 

## Development Repository

Definitions of development objects created and modified using the Development Environment are stored in the Development Repository. By default, Uniface uses SQLite as the default database on Microsoft Windows, but you can configure any supported SQL-capable DBMS as the repository. For more information, see [Configuring a Different Database as the Repository](CreateNonDefaultRepository.md "Uniface uses SQLite as its default Repository. To use another database, you need to configure the Uniface Development Environment after it is installed.").

**Subtopics**

  * [Function Keys, Shortcuts, and Wildcards](defaultKeysEtc.md)  
You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions. 

**Related Information**  

Uniface Development Environment