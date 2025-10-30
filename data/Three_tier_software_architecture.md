[📋 Table of Contents](../toc.md)

---

# Multi-Tier Applications

Uniface applications are typically multi-tier applications, which are split into separate tiers for user interface (presentation), business logic, and data access. 

A multi-tier architecture encompasses the following types of tiers: 

  * [Presentation Tier](Presentation_tier.md "In a three-tier application, the presentation tier is the logical group of components that provide a user interface. In a Uniface web application, these components are dynamic and static server pages, in a desktop application, they are forms and reports.")holds the components that responsible for the user interface. These include server pages, forms, and reports, as well as non-Uniface components, such as JavaServer pages or Microsofts Active Server Pages. 

  * [Business Logic Tier](Business_logic_tier.md "The business logic layer in a three-tier application consists of components that implement business rules, centralizing business logic, and separating it from the user interface and data access. The business logic tier simplifies maintenance and integration of new components and subsystems.")holds the components that handle business rules and task-specific behavior. In Uniface, the business logic tier is composed of session services that centralize complex business rules affecting multiple entities, entity services that handle simple business rules for single entities, other services, and 3GL components. Network and middleware access are encapsulated by the middleware drivers and the Uniface Router. 

  * [Data Access Tier](Data_access_tier.md "The data access tier provides access to the databases and storage devices used by a three-tier application. It is responsible for retrieving data and transforming it into a suitable format for the rest of the application.")contains physical database structures captured in the application model. Uniface ensures physical data access by encapsulating SQL in its DBMS connectors. 

Each application tier needs to be composed exclusively of replaceable components that communicate via well-defined signatures. It is therefore essential to construct components for each tier using component-based development methodology. 

Ideally, it should be possible to deploy multi-tier applications on _n_ -server, _n_ -client networks, with the presentation tier being readily deployable across the Internet. Uniface supports such a distributed environment, including XML streams for transparent communication with Internet-based rich client components. 

Figure 1. Three-Tier Architecture  
![Graphic: Three-tier application architecture](../images/UFB1069.gif)

## Advantages

A multi-tier architecture has the following advantages: 

  * Scalability and deployment flexibilityconcentrating different kinds of logic into specialized components makes it easier to deploy application components in a distributed, scalable environment, reducing network traffic and I/O overheads. 

  * Maintainabilityisolating functionality into specialized components reduces code complexity and makes debugging easier. It also provides a good basis for component-based development and reusability. 

  * Stateless communicationXML is used to communicate between components in the presentation tier and those in the business logic tier. 

  * Enhanced infrastructure independencethe presentation and data access, which are often infrastructure-dependent, are separated from the applications business logic. 

  * A specific set of skills is required for the development of each tier, so tiers can be developed independently of each other. For example, the thin presentation tier allows front-end experts to do their work without being affected by developments taking place in the business logic tier. 

**Subtopics**

  * [Presentation Tier](Presentation_tier.md)  
In a three-tier application, the presentation tier is the logical group of components that provide a user interface. In a Uniface web application, these components are dynamic and static server pages, in a desktop application, they are forms and reports. 
  * [Business Logic Tier](Business_logic_tier.md)  
The business logic layer in a three-tier application consists of components that implement business rules, centralizing business logic, and separating it from the user interface and data access. The business logic tier simplifies maintenance and integration of new components and subsystems. 
  * [Data Access Tier](Data_access_tier.md)  
The data access tier provides access to the databases and storage devices used by a three-tier application. It is responsible for retrieving data and transforming it into a suitable format for the rest of the application.