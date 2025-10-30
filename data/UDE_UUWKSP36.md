[📋 Table of Contents](../toc.md)

---

# Uniface Development Environment

The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications. Application definitions that are created with the Development Environment are stored in the Repository, an SQL-enabled database.

The following topics provide more information on the Development Environment and how to use it.

About Uniface 9

  * About Uniface
  * Uniface Development Environment
  * [Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")
  * [Function Keys, Shortcuts, and Wildcards](defaultKeysEtc.md "You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions.")
  * [Command Line Interface](commandLineInterface.md "Uniface provides a command line interface that enables you to access many functions without actually opening the user interface. By running a Uniface executable \(such as idf.exe or uniface\) with command line switches you can compile objects, debug applications, import and export, specify assignment files, and more.")

|  Getting Started 

  * [Uniface Start Page](tourOfUDE.md "The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications.")
  * [Tutorials](tutorials.md "Uniface Tutorials guide you through the basic steps of developing and deploying Uniface applications for both client/server and web environments.")
  * [Developing a Uniface Application](developingUnifaceApplications.md "Uniface applications are developed using definitions specifying properties and Proc code stored in the Repository. Definitions are compiled and assembled to produce the runtime application.")

---|---  
Developing Applications

  * Uniface Development Paradigm
  * [Modeling Applications](modelingApplications_Intro.md "During application modeling, you capture the data structure, business rules, and default behavior of the application in an application model. The definitions in the application model are reused and inherited by component definitions, although these can override inherited definitions and provide component-specific behavior and characteristics. Templates improve productivity and enforce consistency when defining models.")
  * [Defining Templates](definingTemplates.md "Define templates when you have patterns for data formatting, code modules, property values, and layout that you plan to reuse in many components.")
  * [Constructing Components](definingComponents_Intro.md "During component construction, you define various types of components for accessing, displaying, and manipulating data. You can also incorporate non-uniface components by defining or importing signatures for them.")
  * [Compilation](compilation.md "During compilation, Uniface checks the definition, syntax, and integrity of the object, and generates compiled runtime objects on the $RSO path.")

|  Developing Desktop Applications

  * [Constructing Forms and Reports](definingFormsAndReports.md "Forms and resports are presentation components used in client/server applications.")
  * [Defining Libraries and Global Objects](defingingLibrariesAndGlobalObjects_Intro.md "Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on.")
  * [Define a Startup Shell](definingStartupShells.md "A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.")

Developing Web Applications

  * Developing Web Applications
  * Web Security Guidelines
  * [Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.")

Developing Mobile Apps

  * [Developing Mobile Apps](aboutMobileCrossPlatform.md "Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices.")
  * [Mobile App Layout](mobileAppLayouts.md "Each mobile platform has its own user interface and interaction conventions, which affect the layout of a mobile application. The Mobile App Layout is a framework that maps HTML elements in a DSP layout to generic layout definitions.")

Proc Programming 

  * [Programming in Uniface](programmingInUniface_Intro.md "Uniface provides a great deal of built-in behavior for retrieving, storing, and validating data in an application, making it possible to create a working component in a matter of minutes with no programming at all. However, to provide custom behavior and functionality, you need to use Uniface's Proc language.")
  * [Proc Modules](ProcModules.md "Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules.")
  * [Proc Language](Proc.md "Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties.")

  * [Proc: Statements](Proc_statements_IS.md "The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.")
  * [Proc: Functions](Proc_functions_IS.md)
  * [Proc: Struct Functions](structHelperFunctions.md "Struct functions enable you to get information about a Struct \(such as the number of members it has\), get or set Struct annotations, or perform actions such as inserting and moving Strut members. Syntactically, they are treated as Struct members and are accessed using the de-reference operator \(->\). However, they are not part of the Struct member list and they do not have an index.")

  * [APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.")
  * [APIs: Uniface Components](Operations_of_internal_components.md "Uniface component APIs are internal Uniface components that enable users to interact with many third-party applications and standards and to access public Uniface internal data and functionality. They are activated, as any normal component, by means of calls to their operations.")
  * [Triggers: Standard](Triggers_IS.md "Standard triggers are containers for Proc code that is executed when the event associated with the trigger occurs.")

|  Testing and Debugging

  * [Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")
  * [Debugging Uniface Applications](Debugging1.md "Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.")
  * Uniface Debugger
  * [I/O Message Levels](I_O_message_level.md "Most of the messages that appear in the message frame are those that are determined by the I/O message level. The I/O message level is a number that is determined by adding up the codes of the desired messages.")

Integrating with Other Technologies

  * [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")
  * [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")
  * [Component Integration Editor](Component_Integration_Editor.md "The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform.")
  * [Subsystems](Subsystems.md "Subsystems are named groups of related components that are in the same repository. They enable you to create functional groups when you are modeling and integrating an application, which can be useful for authorization and source control. However, subsytems have no effect on distribution or deployment.")
  * Web Services
  * [C, C++, and Other 3GLs](Integration_with_3GL_Intro.md "Uniface provides an API that makes it possible to integrate Uniface applications and programs created in 3GL programming languages such as C, C++, Visual Basic, Cobol, Fortran, and Pascal.")
  * [COM and DCOM](COMconnnector.md "To connect with COM components, Uniface makes use of the Microsoft's DCOM architecture. Uniface includes a COM connector that provides an interface with DCOM, thereby enabling Uniface components to call and be called by COM components.")

|  Selected Reference Information

  * Uniface Reference
  * [Development Object Properties](devObjectProperties.md "You can view the description of a specific property the selecting it in the Define Properties form and pressing F1.")
  * [Command Line Switches](Command_line_switches.md "When you start a Uniface application or server, you can optionally supply parameters and qualify the session using command line switches. The switches can be used to compile objects, start a utility, provide information on the location of files, apply operating constraints, and so on. They remain in effect for the duration of that application session.")