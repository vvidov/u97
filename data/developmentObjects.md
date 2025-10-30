[📋 Table of Contents](../toc.md)

---

# Development Objects

Development objects are application definitions for logical application units, such as components, fields, properties, messages, variables, and so on. During the build process, development objects are compiled into runtime objects and libraries, which can be packaged into archives for deployment. 

Development objects define the data accessed by the application, the layout and appearance of components, the user interactions, default behavior, and processing performed by the application. 

All development objects are created and maintained using the Development Environment and stored in the Uniface Repository, an SQL-capable database. 

## Types of Development Object

Development objects fall into the following categories:

  * Modeled objectsthe application model comprises entities, fields, relationships, and keys that reflect the application's data structure and default behavior. For more information, see Application Models.

  * Templatesobjects that define reusable patterns and definitions for selected field properties, fields, entities, and components. These server to speed development and enforce consistency when creating new objects. For more information, see Templates.

  * Componentsobjects that define the user interface for different types of applications and server-based business logic. They include server pages for web and mobile applications, forms and reports for desktop applications, and services to handle backend logic for all types of application. For more information, see [Components](components_IS.md "Application components are self-contained, interchangeable software modules that handle application processing. They are technology-independent, so compiled components can be run on any operating system.") and Startup Shells.

  * Libraries and Global Objectsobjects that define resources and code that can be accessed by all components of desktop applications. For more information, see Libraries and Global Objects.

  * Signaturesobjects that describe the remote interfaces of components. These include both Uniface components and third-party components such as web services or C components. For more information, see [Integrating with Other Technologies](applicationIntegration.md "The Uniface architecture enables you to integrate Uniface and non-Uniface components in a single application, and to deploy the application on a large variety of platforms and technologies.") and Signatures.

  * Deployment archive definitionsobjects that define the contents of the deployment archive files for use in deploying the application. For more information, see [UAR Files](deploymentArchives.md "A Uniface Deployment Archive \(UAR\) file is compressed file containing application resources, such as compiled components, global objects, descriptors, and other application files.").

## Development Object Definitions

Development object definitions include:

  * Common object properties, such a the object name and description.

  * Object-specific properties, such as the interface to the database or the widget used to display field data.

  * Proc containers called triggers, which define the action taken when a specified event occurs or an operation (method) is activated. 

  * Child objects (for example, an entity has fields as child objects).

  * Inheritance relationships (for example, an entity in a component can inherit properties and code from an entity in the application model).

**Subtopics**

  * Names of Uniface Objects  
When naming Uniface objects, use the allowed syntax for the object name and avoid using words that are reserved for use within Uniface and your own environment, including your operating systems and DBMSs. 
  * Uniface Defaults for New Model Objects  
Defaults are used when you create or generate a new application shell, component, entity, or field. The defaults are stored in the Repository as regular definitions under a reserved name. 
  * Reserved Words  
Reserved words are terms that cannot be used to name your Uniface objects. 
  * Retrieve Profile Characters  
A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.
  * Maximums  
The maximum values that occur throughout Uniface are inherent limits that you need to consider as you develop applications. Your DBMS or operating system may impose further restrictions of its own. 
  * [Defining Development Objects](definingDevelopmentObjects.md)  
Use the editors available from the Editors menu to create and edit the various Uniface development objects.

**Related Information**  

Uniface Repository