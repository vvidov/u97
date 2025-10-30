[📋 Table of Contents](../toc.md)

---

# Components 

Application components are self-contained, interchangeable software modules that handle application processing. They are technology-independent, so compiled components can be run on any operating system.

Component functionality can be addressed via its interfaces. These are defined in component signatures that describe the component's public operations and related parameters.

Uniface enables you to define different types of components to suit different requirements. Thus you can define forms for client/server applications or server pages for Web applications, and services for functionality that requires no user interface. 

Most components are based on data defined in the application model, thereby inheriting all the entity and field definitions, but it is also possible to have components use entities that are not defined in the model. Non-modeled entities can be useful if you need to define transient information that does not need to be stored or reused.

Like entities and fields, components have associated triggers where you can define component-level processing using Proc. The available triggers depend on the type of component. 

Uniface enables you to develop components manually or generate the components for a 3-tier architecture. You can also use component templates to capture generic definitions for components. To construct and edit components, you can use the appropriate editor for the component type in the Uniface Development Environment. 

## Uniface Component Types

The different types of Uniface component serve different functions and result in runtime objects with different file extensions. 

![Note icon](../images/note_icon.gif)Note: All components share the same component namespace, so component names must be unique, regardless of the type of component. For example, it is not possible to have a dynamic server page _and_ a form called PURCHASE_ORDER.

Table 1. Uniface Component Types  Component |  Runtime File Extension |  Purpose  
---|---|---  
Dynamic Server Pages |  .dsp |  Browser-based user interface component for web and mobile applications. It enables users to view, create, and modify data. Data in the component can be partially and dynamically updated. Some processing can be done in the browser using JavaScript.  
Static Server Pages |  .usp |  Browser-based user interface component for web applications. It only supports updates to the whole page, so it is less interactive than dynamic server pages.   
Forms |  .frm |  User interface component for a Windows or character-based application. It is executed locally as a modal or non-modal component and provides the user interface so users can view, create and change data.   
Reports |  .rpt |  Presentation component for a client/server application that is used only to print data. It can be run locally or remotely, but it has no user interface and cannot be used to update the database.   
Services |  .svc |  Business logic component that can be run locally or remotely to provide application processing that does not require user interaction.  
Session Services |  .ssv |  Business logic component that provides task-specific processing, such as complex calculations or database I/O for multiple entities (database tables).  
Entity Services |  .esv |  Business logic component for handling data I/O for a single entity (database table).  
Startup Shells |  .aps |  Main executable component of a desktop or mobile application, or customized Uniface Server.  
  
**Subtopics**

  * Presentation Components  
Presentation components are used to present and gather information. They provide the user interface that enable users to interact with the data.
  * [Business Logic Components](businessLogicComponents.md)  
Business logic components typically handle data processing and manipulation tasks, providing services to other components. The Uniface logic components are the service, session service, and entity service
  * Component Entities  
Component entities define the data used by a component. 
  * [Component Data Structure](componentStructure.md)  
Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other. 
  * [Component Layout](componentLayout.md)  
A presentation component's layout is the way it presents data to the user, either on screen or in print. The layout usually reflects the component's data structure, although this is not visible in the runtime component. For form components, it is possible to change the layout at runtime using Proc, for example repositioning fields to ignore entity boundaries. 
  * Proc for Handling Components  
Component-based development enables you to create multi-tier applications.
  * Component Instances  
A component instance is a runtime version of a Uniface or non-Uniface component. It is possible to have multiple instances of the same component running simultaneously.
  * Component Variations  
A component variation is a component object definition, originally inherited from a model object, and subsequently modified.
  * Component Variables  
Component variables are temporary, named data storage areas for a component. They are available to all Proc code in the component.

**Related Information**  

[Constructing Components](componentDevelopmentProcess.md "The type of components you create depend on the architecture of the application. Desktop applications use forms for the user interface whereas web applications use server pages. All applications can use services to handle the business logic, but it you're application is multi-tier, you will also need session services for data access.")

Communicating with Other Components