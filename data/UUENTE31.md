[📋 Table of Contents](../toc.md)

---

# Define Component Entity Profile

Define a reusable retrieve profile to retrieve component entities for updates. 

## Fields

Specify a retrieve profile in any combination of fields on the form. Click OK to save the profile and enable it. The retrieve profile is valid only for the current Uniface session. 

  * [Component](COMPONENT_GLOBAL_UPDATES.md "Specify the name of, or a retrieve profile for, the components containing the objects to update.")

  * [Model Name](MODEL_GLOBAL_UPDATES.md "Enter the name or a retrieve profile for the application model containing the objects to be updated.")

  * [Entity Name](NAME_GLOBAL_UPDATES_ENTITIES.md "Enter the name or a retrieve profile for the entities to be modified.")

  * [Supertype](SUBTYPE_OF_GLOBAL_UPDATES.md "Name of the entity of which the current entity is a subtype.")

  * [Description](GLOBAL_UPDATES_DESC.md "A description that you can use for information and retrieval purposes.")

  * [DBMS Path](DBMSPath_U_DBMS.md "DBMS path assignment to use when storing occurences of this entity.")

  * [Entity Service](EntityService_U_OBJSVC.md "Name of the entity service that will handle data access for this entity.")

  * [Entity Interface Type](EntityInterfaceType_UENT_INTFTYPE.md "Indicates how the physical storage format of an entity is defined - as shorthand codes or using a template")

  * [Entity Interface Shorthand](EntityInterfaceShorthand_UENT_INTF.md "Entity interface definition specifying the physical storage format of the entity in the database")

  * [Entity Interface Shorthand](EntityInterfaceShorthand_UENT_INTF.md "Entity interface definition specifying the physical storage format of the entity in the database")

  * [Minimum Records](MinRecords_U_MINR.md "Minimum number of records this entity must have in the component data structure.")

  * [Maximum Records](MaxRecrods_U_MAXR.md "Maximum number of records allowedthis entity can have in the component data structure.")

  * Border

  * [Locking](Locking_U_UPD.md "Locking strategy to use when saving data for this entity")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")

**Related Information**  

[Retrieve Profile Characters](PROFILE_CHARACTERS.md "A retrieve profile is used to control the scope of the data to be retrieved from the database. It consists of one or more values for one or more fields in an entity, often containing profile characters. In essence, a retrieve profile is a search query.")