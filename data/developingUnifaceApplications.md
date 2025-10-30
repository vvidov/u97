[📋 Table of Contents](../toc.md)

---

# Developing a Uniface Application

Uniface applications are developed using definitions specifying properties and Proc code stored in the Repository. Definitions are compiled and assembled to produce the runtime application. 

## Before You Begin

Before starting development, ensure the Uniface Development Environment is installed and configured for your environment. In a multi-developer environment, this may include the use of source code control system, and access permissions.

To develop an application in Uniface:

  1. Optionally, define templates that can be used in defining the application model, such as field interface, syntax, and layout templates.

_Templates_ enable you to model and develop Uniface applications more quickly and consistently.

  2. Define an application model to capture the data structure, business rules, and default behavior of the application. As much as possible, define common and default behavior in the model and templates, rather than in components.

The application model defines entities and fields, their relationships and keys, and default behavior such as delete locking strategies, delete constraints, and triggers. Entities in the application model can be reused in components.

  3. Define reusable objects such as menus, messages, constants, and global variables and constants.

  4. Optionally, define component templates to use in creating components that share common behavior.

For example, if you need to create a number of components for browsing different entities, a component template can make it easier, faster, and more consistent.

  5. Construct the application components. 

Application components include presentation components (such as forms and server pages), services that can define business logic and data access, and the startup shell.

The component data structure can make use of entities defined in the application model, and you can also create components based on component templates.

  6. Enhance or alter the default behavior of component (inherited from the model or automatically provided by Uniface) by setting properties, and programming behavior using Proc.

  7. Define component signatures for external components (if applicable).

Uniface enables you to integrate non-Uniface components into the application, providing both call-in and call-out support for a wide variety of component implementations. 

  8. Compile, test, and debug components individually and the application as a whole.

  9. Create a deployment archive (UAR) file containing the files needed to deploy and update the application.

## What to Do Next

When the application is complete, it can be deployed and configured in the production environment.

**How To**  

[Defining Templates](definingTemplates.md "Define templates when you have patterns for data formatting, code modules, property values, and layout that you plan to reuse in many components.")

[Modeling the Application](Define_an_application_model.md "The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.")

[Constructing Components](componentDevelopmentProcess.md "The type of components you create depend on the architecture of the application. Desktop applications use forms for the user interface whereas web applications use server pages. All applications can use services to handle the business logic, but it you're application is multi-tier, you will also need session services for data access.")

[Defining Libraries and Global Objects](defingingLibrariesAndGlobalObjects_Intro.md "Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on.")

[Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")

[Compiling Objects](Compile_a_component.md "When you compile objects \(or analyze models\), Uniface checks the definition, syntax, and integrity of the object, generates descriptors, and stores the compiled object, either on the file system or in the Repository.")

[Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")

[Define and Create UAR Files in the Development Environment](Define_the_Deployment_Archive_file.md "Before deploying a Uniface application, you need to create a Uniface Archive \(UAR\) file containing the runtime files.")

**Related Information**  

Development Considerations for Performance and Scalability

Programming in Uniface