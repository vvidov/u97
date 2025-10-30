[📋 Table of Contents](../toc.md)

---

# Getting Started

Welcome to Uniface, the most productive environment for building, renewing, and integrating complex enterprise applications. 

## What's New in Uniface 9.7?

  * What's New in Uniface 9.7.03

  * What's New in Uniface 9.7.02

  * What's New in Uniface 9.7.01

  * Uniface 9.7: Documentation Updates for Patches and Service Packs

  * Uniface 9.7: Changes in Proc

  * Uniface 9.7: Changes in Configuration Settings

The following topics provide an overview of information about Uniface and how to use it.

About Uniface 9

  * About Uniface
  * Uniface Development Environment
  * [Function Keys, Shortcuts, and Wildcards](defaultKeysEtc.md "You can access menus, retrieve data, and enter and manipulate data using keyboard shortcuts and mouse actions.")

|  Getting Started 

  * Installing and Configuring Uniface
  * [Developing a Uniface Application](developingUnifaceApplications.md "Uniface applications are developed using definitions specifying properties and Proc code stored in the Repository. Definitions are compiled and assembled to produce the runtime application.")
  * Tutorials

---|---  
Developing Applications

  * Uniface Development Paradigm
  * Modeling Applications
  * [Defining Templates](definingTemplates.md "Define templates when you have patterns for data formatting, code modules, property values, and layout that you plan to reuse in many components.")
  * [Constructing Components](definingComponents_Intro.md "During component construction, you define various types of components for accessing, displaying, and manipulating data. You can also incorporate non-uniface components by defining or importing signatures for them.")
  * [Compilation](compilation.md "During compilation, Uniface checks the definition, syntax, and integrity of the object, and generates compiled runtime objects on the $RSO path.")
  * [Debugging Uniface Applications](Debugging1.md "Debugging is the process of finding and fixing errors in applications. Usually this occurs during development, but you may also need to debug applications that are experiencing performance problems. Uniface provides tools and Proc instructions to help you debug applications during development and to monitor and control the execution of Proc code in a running application.")
  * [Setting Development Preferences](DEFINING_YOUR_PREFERENCES.md "You can set preferences for the Uniface Development Environment using the Utilities menu.")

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
  * Mobile App Layout

Proc Programming 

  * Programming in Uniface
  * Proc Modules
  * Proc Language

|  Testing and Debugging

  * [Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")
  * Uniface Debugger

Integrating with Other Technologies

  * [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.")
  * [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")
  * [Component Integration Editor](Component_Integration_Editor.md "The Component Integration Editor enables you to view and edit the component model. It provides an overview of the components in an application and the interactions between them. You do not need to know the internal details of the components, just their interfaces and the tasks they perform.")
  * Subsystems
  * Web Services
  * C, C++, and Other 3GLs
  * [COM and DCOM](COMconnnector.md "To connect with COM components, Uniface makes use of the Microsoft's DCOM architecture. Uniface includes a COM connector that provides an interface with DCOM, thereby enabling Uniface components to call and be called by COM components.")

|  How Uniface Works

  * Trigger Activation
  * Uniface I/O Behavior
  * [Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.")
  * Data Storage
  * [Communicating with Other Components](component_communication.md "Instances of Uniface components can communicate with each other synchronously or asynchronously, either locally \(in the same process\), or remotely \(between different processes, which may be on different hosts\).")
  * Structure Editor

Deployment and Configuration

  * [Deploying Applications](appDeployAndConfigure.md "Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure.")
  * [Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

|  Running Applications

  * Uniface Runtime Paradigm
  * [Deploying Applications](appDeployAndConfigure.md "Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure.")
  * [Uniface Runtime Environment](deploymentTools.md "The Uniface runtime environment includes executables, servers, and drivers that enable Uniface to run on almost all platforms and deployment environments. It also includes tools for deploying Uniface applications into the runtime environment.")
  * [DBMS Support](dbmsSupport_Intro.md "Uniface applications are typically enterprise applications that need to access data on one or more databases or database systems. Uniface enables applications to connect to a wide variety of data sources, including relational databases, files, or directory servers.")
  * Platform Support
  * Universal Request Broker