[📋 Table of Contents](../toc.md)

---

# Uniface Development Paradigm

Uniface application development is model-driven. When developing Uniface applications, you model the application data and behavior before constructing components based on the model. 

The Uniface paradigm for developing enterprise applications is encapsulated by the phrase _Model, Construct, Build, and Deploy_.

  * _Model_ entities the describe the data and define templates that can be reused by other objects.

  * _Construct_ application components that reuse the modeled entities and templates. 

  * _Build_ the application components into runtime objects and files that are then packaged into Uniface archive files, ready for deployment. 

  * _Deploy_ application archive files in your testing or production environment. 

It is also possible to _Integrate_ Uniface applications with a wide range of technologies, such as web services, email, COM, C and C++ programs, and Java.

## Modeling and Construction

During modeling and construction, you define development objects, which are definitions for application data, components, libraries, menus, and other modules. These definitions are stored in a relational database, known as the Repository. 

Modeled entities are development objects that represent the application data and their default behavior. These can then be re-used by components, which inherit the properties and code defined in the entity. During component construction, you can override inherited definitions, and add component-specific behavior and characteristics. You can also define templates for selected properties, which helps to improve productivity and enforce consistency when defining models. For more information, see [Modeling Applications](modelingApplications_Intro.md "During application modeling, you capture the data structure, business rules, and default behavior of the application in an application model. The definitions in the application model are reused and inherited by component definitions, although these can override inherited definitions and provide component-specific behavior and characteristics. Templates improve productivity and enforce consistency when defining models.").

In many of the development objects that you create during modeling and construction, you can write code to control application processing and behavior. Uniface uses Proc for logic interpreted by the Uniface Virtual Machine, and JavaScript for logic interpreted by browsers. Both are defined from within the Development Environment. For more information, see [Programming in Uniface](programmingInUniface_Intro.md "Uniface provides a great deal of built-in behavior for retrieving, storing, and validating data in an application, making it possible to create a working component in a matter of minutes with no programming at all. However, to provide custom behavior and functionality, you need to use Uniface's Proc language.") and [Proc](Proc_IS.md "Proc is Uniface's procedural scripting language. It is used to define application behavior that is not available by default or cannot be captured in development object properties.").

## Building

During the build process, the development objects are compiled into runtime objects, ready for testing and deployment. Runtime objects comprise executable components, libraries, descriptors, and other resources required by the application. For more information, see Uniface Runtime Objects.

Uniface provides a pre-configured runtime environment for unit testing and debugging components and applications. The testing environment is a standalone version of a runtime environment, and features a Uniface Router, Uniface Server, and Apache Tomcat web application server. For more information, see [Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.").

## Deployment

The runtime objects generated at the end of the build process can be packaged into Uniface archive files (UARs) that are deployed into the Uniface runtime environment. Configuration files enable you to define the locations of application archives, databases, and other resources, and to set platform-specific defaults for application modules. For more information, see [Deploying Applications](appDeployAndConfigure.md "Deploying a Uniface application entails packaging and distributing the application resources to the most appropriate locations in the infrastructure.").

## Integration

Uniface can also integrate with a wide range of technologies, such as Web services, email, COM, C and C++ programs, and Java. This makes it possible to use Uniface in complex systems that maintain critical enterprise data supporting vital business processes, such as Web-based online shopping, salary administration, and inventory control. For more information, see [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.").

**Subtopics**

  * [Developing a Uniface Application](developingUnifaceApplications.md)  
Uniface applications are developed using definitions specifying properties and Proc code stored in the Repository. Definitions are compiled and assembled to produce the runtime application. 
  * [Development Objects](developmentObjects.md)  
Development objects are application definitions for logical application units, such as components, fields, properties, messages, variables, and so on. During the build process, development objects are compiled into runtime objects and libraries, which can be packaged into archives for deployment. 
  * [Proc](Proc_IS.md)  
Proc is Uniface's procedural scripting language. It is used to define application behavior that is not available by default or cannot be captured in development object properties. 
  * [Libraries](libraries.md)  
Libraries are named collections of objects. Most of the objects that a library contains are globally accessible at runtime and are therefore known as global objects. However, a library can also contain include Proc, which are fragments of Proc code that can be injected into Proc during compilation. 
  * [Global Objects](globalObjects.md)  
A global object is a reusable, technology-independent object that is centrally stored and available to all components running on a given host, regardless of the deployment environment.
  * [Inheritance](inheritance_1.md)  
Inheritance is a mechanism that enables object definitions to use structures and properties defined for other objects so that changes applied in one definition are automatically applied to the objects that use the definition. This makes it possible to define common behavior in one place instead of everywhere that it is used, making it much easier to maintain the application. For example, every component that uses an entity inherits the definitions for that entity.
  * Uniface Development Environment  
The Uniface Development Environment is an integrated collection of tools for building and integrating the components and libraries required for Uniface web, desktop, and mobile applications. Application definitions that are created with the Development Environment are stored in the Repository, an SQL-enabled database.

**Related Information**  

Uniface Development Environment

Uniface Runtime Objects

[Development Objects](developmentObjects.md "Development objects are application definitions for logical application units, such as components, fields, properties, messages, variables, and so on. During the build process, development objects are compiled into runtime objects and libraries, which can be packaged into archives for deployment.")

[Proc Language](Proc.md "Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties.")