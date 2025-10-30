[📋 Table of Contents](../toc.md)

---

# Component Subtypes

A component subtype is an entity subtype for use within a particular component. Uniface can generate a set of component subtypes from each entity defined as a business object in the application model, regardless of whether it is an entity supertype or a functional subtype. 

A component subtype is specialized in the following ways: 

  * It has a default set of properties relevant for use within the component type for which it is created. 

For example, in a session service subtype (SSV), the Default Data Access property is set by default to DBMS Path so that the session service handles communication with the data access tier. You can change this default property to Entity Service so that communication with the data access tier is delegated to the related entity service. 

  * In the Model Editor and Component Editor, only those triggers relevant for use within the target component type are shown and the compiler ignores those that are irrelevant. 

For example, in a RPT subtype, no Write trigger is provided because this trigger has no relevance for the report component. 

Uniface can generate the following component subtypes:

Subtype | Component Use  
---|---  
FRM | Form  
USP | Server page  
RPT | Report  
SVC | Service  
SSV | Session service  
ESV | Entity service  
  
## Fields in Component Subtypes

Each field defined in the parent is replicated to the component subtypes that are generated from the parent. 

Note that the database setting (the DBMS Path property) defined in the parent is inherited by the component subtypes. If the value of the DBMS path property for the entity is Not in database, the fields cannot be in the database either. Therefore, the Characteristics property of fields in component subtypes is not editable if this property is defined as Database in the corresponding field in the parent. 

However, if the Characteristics property of the field in the parent is defined as Non-database, Control or Boilerplate, you can modify the property in the corresponding field in each of the component subtypes to any value other than Database. 

**Related Information**  

Generating Component Subtypes