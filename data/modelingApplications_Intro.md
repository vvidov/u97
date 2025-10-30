[📋 Table of Contents](../toc.md)

---

# Modeling Applications

During application modeling, you capture the data structure, business rules, and default behavior of the application in an application model. The definitions in the application model are reused and inherited by component definitions, although these can override inherited definitions and provide component-specific behavior and characteristics. Templates improve productivity and enforce consistency when defining models. 

## Overview

The documentation in this collection provides detailed information about application models and templates and how to define them using the Uniface Development Environment. Model definitions and templates are first development objects you define when developing a Uniface application, so information about development objects is also covered here, including naming rules and reserved words.

**Subtopics**

  * [Development Objects](developmentObjects.md)  
Development objects are application definitions for logical application units, such as components, fields, properties, messages, variables, and so on. During the build process, development objects are compiled into runtime objects and libraries, which can be packaged into archives for deployment. 
  * Templates  
Templates are development objects that make it possible to reuse and dynamically inherit object properties and code. This can speed application development and simplify component maintenance. Templates also make it possible to apply standards and guidelines and to implement generic presentation and behavior definitions.
  * Application Models  
The Uniface _application model_ is a set of definitions that describe the data structure, default properties for defining and displaying data, and default application behavior. Objects in the model can inherit definitions from each other, and model definitions are subsequently inherited by components based on the model.
  * [Entities](entities.md)  
An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use. 
  * [Fields](fields.md)  
Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface. 
  * [Keys](keys.md)  
Keys provide a mechanism for uniquely identifying occurrences of entities, for maintaining relationships between entities, and for improving data retrieval. Once defined in the model, Uniface can automatically handle all processing related to referential integrity, locking, and foreign key transport.
  * Relationships  
Relationships define associations between one entity and another. Relationship development objects specify the primary or candidate keys to be used in maintaining the association, as well as the delete constraints to be used when deleting occurrences in the related entities.

**Related Information**  

Design Considerations for Performance and Scalability