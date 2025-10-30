[📋 Table of Contents](../toc.md)

---

# Define Functional Subtype

Create new subtypes of the current entity, or modify the definitions of existing subtypes. 

## Fields

  * Entity [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [DBMS Path](DBMSPath_U_DBMS.md "DBMS path assignment to use when storing occurences of this entity.")

  * [Entity Service](EntityService_U_OBJSVC.md "Name of the entity service that will handle data access for this entity.")

  * [Minimum Records](MinRecords_U_MINR.md "Minimum number of records this entity must have in the component data structure.")

  * [Maximum Records](MaxRecrods_U_MAXR.md "Maximum number of records allowedthis entity can have in the component data structure.")

  * [Border](BORDER.md "Indicates whether a border is displayed around the field or entity when it is painted. This definition is only relevant in character mode.")

  * [Locking](Locking_U_UPD.md "Locking strategy to use when saving data for this entity")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

## How to

To define a new subtype, choose  Go To  ► Subtypes  and enter the name and properties of the subtype. 

**Related Information**  

[Subtype Entities](functionalSubtypes.md "Subtype entities \(also referred to as subtypes\) are specializations of entities. A subtype is the equivalent of an alias for a relational table and does not exist as a physical table in its own right. Fields and relationships defined for the supertype entity \(the entity specialized by the subtype\) are reproduced in the subtype. Uniface distinquishes between functional subtypes and component subtypes.")

[Defining Modeled Entities](Define_an_entity_within_an_application_model.md "Use the Model Editor to define entities in the model.")