[📋 Table of Contents](../toc.md)

---

# Constructing Service Components

Create service components if you need to separate business from presentation logic or provide functions or calculations that can be used by multiple components. 

Unlike presentation components, you define the component entities and structure in the Structure window rather than a layout editor.

  1. Define the component data structure. See [Define the Component Structure of Services](defineComponentDataStructureServerPagesServices.md "Unlike presentation components, you define the component entities and structure in the Structure window rather than a layout editor.").

  2. Set the component and service properties. (Choose Go To ► Control Properties and Service Properties.) 

Pay particular attention to the following properties:

     * Libraryspecify the library for global objects if the service is not self-contained.

     * Behavior

     * Attach to Parent

     * Self-Contained

  3. In the Operations trigger, define one or more operations to program the service functionality.

Keep in mind that some Proc statements are not appropriate for use in a service, and self-contained services have restrictions on the use of global definitions. 

  4. Compile and test the component.

## What to Do Next

At runtime, use the [SERVICES_EXEC] section in the client assignment file to specify the location of the service. On the server, use the [ENTITIES] and [FILES] sections to specify the location of entities and non-DBMS files.

**Subtopics**

  * [Define the Component Structure of Services](defineComponentDataStructureServerPagesServices.md)  
Unlike presentation components, you define the component entities and structure in the Structure window rather than a layout editor.
  * Restrictions on Proc for Services  
Because service components do not allow user interaction, you cannot use Proc statements that display data or expect data data input.

**Related Information**  

Restrictions on Proc for Services

Component Entities

[Component Data Structure](componentStructure.md "Every component has a data structure that defines the entities used in the component and the path required to access the data. If a component contains two modeled entities that have a relationships with each other, the data structure must reflect this relationship by having one entity nested inside the other.")

[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.")