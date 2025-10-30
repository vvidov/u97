[📋 Table of Contents](../toc.md)

---

# Business Logic Components

Business logic components typically handle data processing and manipulation tasks, providing services to other components. The Uniface logic components are the service, session service, and entity service

The type of component you choose depends on the type of task the service has to handle and the overall application architecture. For most business logic, such as database queries and calculations, you can use the service component. 

For a multi-tier architecture, you can use session and entity services to mediate data access. The session service handles complex business rules affecting multiple entities. The entity service handles simple business rules for single entities. It is used for strategic reasons in distributed deployment environments that require centralized execution of simple business rules and centralized control of data access. 

**Subtopics**

  * Services  
Service components are designed to handle most Uniface application processing. They usually group together those entities that are needed to support the processing of a business object, such as an order or a customer. For example, an order update service could combine entities used to update both customer and order entities. 
  * Session Services  
Session Service components define task-specific behavior for components in the presentation tier. For example, a user enters information to update a customer using a form component, but the session service actually performs the data update. 
  * Entity Services  
Entity Service components implement simple business rules upon a single entity. They hide business logic and database access from the visible presentation component, acting as an intermediary component between the entity and the database. 

**Related Information**  

Business Logic Tier