[📋 Table of Contents](../toc.md)

---

# Application Models

The Uniface _application model_ is a set of definitions that describe the data structure, default properties for defining and displaying data, and default application behavior. Objects in the model can inherit definitions from each other, and model definitions are subsequently inherited by components based on the model.

The application model itself cannot be executed, but it is used by executable components. If your application needs to access a database, the components _must_ be based on the model. Objects in the application model represent the tables, rows, keys, and relationships in a database.

Table 1. Database Objects in the Application ModelDatabase Object | Application Model Object  
---|---  
Schema | Application model  
Table | Entity  
Column | Field  
Row | Occurrence  
Primary key  | Primary key  
Relationship | Relationship  
Alias | Subtype entity  
  
Subtype entities provide a way of specializing entities for use in different contexts. For example, you can define subtype entities for use in specific types of components, or to enable you to reference the same entity twice (for example, as manager and as employee).

It is also possible to define non-database entities to reflect transient behavior or other application structures. 

An application model can also contain DTDs that define the data structures of external components, or of data that is exchanged between components.

You can also define default business logic in the application model. Defining business logic in the application model makes it easier to construct components and to maintain the application, because a change made in the model is inherited (except where it is overridden by component-specific definitions). It is possible (and advised) to define a large amount of default behavior and functionality in model definitions and templates. 

An application can use more than one model and inter-model relationships are supported. 

You can create diagrams to present one or more graphical views of the application model. The diagrams can show entities and their relationships, including data relationships or inheritance relationships. You can print or export the diagrams in a variety of formats for use in application documentation. 

It is possible to load data definitions from existing databases and CASE tools into the application model.

**Subtopics**

  * [Inheritance from the Application Model](modelInheritance.md)  
When a component uses entities defined in the application model, it inherits definitions from the application model.
  * [Modeling the Application](Define_an_application_model.md)  
The application model defines the data definitions and default behavior for Uniface components accessing the data. The more that is defined in the model, the less work you need to do later when constructing components.
  * [Importing Data Definitions From a DBMS](LOADING_DATA_DICTIONARY_DEFINITIONS_FROM_A_DBMS.md)  
For some databases, you can import the data dictionary definitions of an existing database into the application model using the Load Definitions utility. 
  * [Load Facilities and Referential Integrity](LOAD_FACILITIES_AND_REFERENTIAL_INTEGRITY.md)  
Referential integrity can be temporarily violated while loading large amounts of data in related entities. Uniface provides utilities that allow large-scale loading of data into Uniface; 
  * [Importing and Exporting CASE Definitions](Load_CASE_definitions.md)  
If you have developed a model in a CASE modeling tool , you can import the definitions into a Uniface application model. 

**Related Information**  

[Entities](entities.md "An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use.")

[Fields](fields.md "Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface.")

[Keys](keys.md "Keys provide a mechanism for uniquely identifying occurrences of entities, for maintaining relationships between entities, and for improving data retrieval. Once defined in the model, Uniface can automatically handle all processing related to referential integrity, locking, and foreign key transport.")

Relationships

[Uniface DTDs](Document_Type_Definition_DTD.md "A Document Type Definition \(DTD\) defines rules for the structure of an XML stream. In Uniface, a DTD is a development object that includes DTD definitions and a default mapping between the elements defined by the DTD and component fields and entities.")