[📋 Table of Contents](../toc.md)

---

# Uniface Development Environment

The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications. Application definitions that are created with the Development Environment are stored in the Repository, an SQL-enabled database.

Figure 1. Uniface Development Environment  
![Start Page of the Uniface Development Environment](../images/startScreen.png)

## Start Page

The Start Page provides quick access to the most commonly-used editors, based on the type of application you are developing. The editors listed in the middle panel depend on the type of application theme selected. 

  * Mobileto create web applications specifically for mobile devices, you need to provide a user interface with Dynamic Server Pages and the server-side business logic with Service components. For more information, see [Developing Mobile Apps](aboutMobileCrossPlatform.md "Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices.").

  * Webto create enterprise web applications, you can use both Dynamic and Static Server Page components for the user interface, and Services for the server-side business logic. For more information, see Developing Web Applications.

  * Desktoptraditional client/server applications use Forms for the user interface. Reports for printing, and Services for business logic. 

  * Integrationto integrate third-party components with Uniface, you need to define signatures that describe the public interfaces. You can organize components into subsystems using the Signature editor. For more information, see [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.") and [Defining Subsystems](Creating_a_subsystem.md "Use the Component Integration Editor to define subsystems.").

The Start Page also lists any shortcuts you may have created to specific components and other development objects. For more information, see Working with Shortcuts.

## Editors

You can also open editors from the Editors menu, which provides access to even more editors for creating specialized services, libraries, global objects, and templates.

Table 1. Editors Available from the Start Page Icon  |  Editor |  More Information  
---|---|---  
![Model icon](../images/icModel.png) |  Model Editor |  [Application Models](models.md "The Uniface application model is a set of definitions that describe the data structure, default properties for defining and displaying data, and default application behavior. Objects in the model can inherit definitions from each other, and model definitions are subsequently inherited by components based on the model.")  
![Application Startup Shell icon](../images/icAps.png) |  Startup Shell |  [Startup Shells](startupShell.md "A startup shell is an application module used to initialize and run an application \(Windows or character-based\) or application server. For mobile apps, it is a development object that specifies the properties required to generate a deployable mobile app.")  
![Dynamic Server Page icon](../images/icDsp.png) |  Dynamic Server Page Editor |  [Dynamic Server Pages](DynamicServerPages.md "Dynamic Server Pages\(DSP\) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.")  
![Static Server Page icon](../images/icUsp.png) |  Static Server Page Editor |  [Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")  
![Service icon](../images/icService.png) |  Service Editor |  [Services](serviceComponents.md "Service components are designed to handle most Uniface application processing. They usually group together those entities that are needed to support the processing of a business object, such as an order or a customer. For example, an order update service could combine entities used to update both customer and order entities.")  
![Form icon](../images/icForm.png) |  Form Editor |  [Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")  
![Report icon](../images/icReport.png) |  Report Editor |  [Reports](reportComponents.md "Report components are used to print data. They have no user interface and cannot be used to update the database. Because they are intended for print output, reports make use of headers, trailers, and break frames to format data and control printing.")  
![Assembly Workbench](../images/icAssembly.png) |  Component Integration Editor |  [Component Integration Editor](Component_Integration_Editor.md "The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform.")  
![Signature icon](../images/icSignature.png) |  Signature Editor |  [Signature Editor](Signature_Editor_1.md "The Signature Editor enables you to define, edit, and compile component signatures for both Uniface and non-Uniface components.")  
  
## Menus

Options available on the menus depend on the current context (that is, the editor and development object that have focus).

  * Fileactions for the current context or object 

  * Editediting options for occurrences of the current context or object

  * Viewview options for the current context or object

  * Editorseditors for development objects, libraries, and templates

  * Go to administration tools, and application-related editors 

  * Utilitiesmiscellaneous tools and utilities

  * Helpget help and access documentation

In addition, a Setup menu is available by clicking the Uniface icon in the title bar. It enables you to make definitions that are specific to your Uniface installation, such as the colors in the USYS color palette, the default printer setup, and so on. 

## Development Repository

Definitions of development objects created and modified using the Development Environment are stored in the Development Repository. By default, Uniface uses SQLite as the default database on Microsoft Windows, but you can configure any supported SQL-capable DBMS as the repository. For more information, see [Configuring the Database Connector](Set_the_database_connector_version.md "When Uniface is installed, it is configured to use the default database for the platform. In most cases, you will need to configure Uniface to connect to a different database, or to several databases.").

**Related Information**  

[Uniface Tools and Servers](UnifaceToolsAndServers.md "Uniface provides many tools and servers for developing, integrating, deploying, and running complex, component-based applications. Some tools are available in the Uniface Development Environment, others are standalone utilities. Many utilities are available from the command line, enabling them to be used in batch mode.")

[Uniface Start Page](tourOfUDE.md "The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications.")