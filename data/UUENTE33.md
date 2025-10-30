[📋 Table of Contents](../toc.md)

---

# Define Component Entity Property Updates

Define global updates for the properties of entities defined in components. 

Apply updates to all component entities currently retrieved in the update session. These updates are not saved for subsequent Uniface sessions. 

![Caution icon](../images/caution_icon.jpg)Caution:

Exercise great care in modifying multiple objects. Changes you make can significantly alter the behavior of your application. If you accidentally retrieve some objects that should not be changed, or change an important property, the application may no longer work. Once changes have been applied and saved, they cannot be revoked.

## Fields

Select the check box for the properties you want to update and specify the changes. 

If you select an item and leave the adjacent field empty, all instances of that property will be cleared when applied.

Click OK to update the properties. 

  * [Description](GLOBAL_UPDATES_DESC.md "A description that you can use for information and retrieval purposes.")

  * [DBMS Path](DBMSPath_U_DBMS.md "DBMS path assignment to use when storing occurences of this entity.")

  * [Entity Service](EntityService_U_OBJSVC.md "Name of the entity service that will handle data access for this entity.")

  * [Entity Interface Type](EntityInterfaceType_UENT_INTFTYPE.md "Indicates how the physical storage format of an entity is defined - as shorthand codes or using a template")

  * [Entity Interface Shorthand](EntityInterfaceShorthand_UENT_INTF.md "Entity interface definition specifying the physical storage format of the entity in the database")

  * [Entity Interface Shorthand](EntityInterfaceShorthand_UENT_INTF.md "Entity interface definition specifying the physical storage format of the entity in the database")

  * [Field List](FieldList_FLIST.md "Specifies the component entity fields that Uniface manages at run time.")

  * [Minimum Records](MinRecords_U_MINR.md "Minimum number of records this entity must have in the component data structure.")

  * [Maximum Records](MaxRecrods_U_MAXR.md "Maximum number of records allowedthis entity can have in the component data structure.")

  * Border

  * [Locking](Locking_U_UPD.md "Locking strategy to use when saving data for this entity")

## How to

[Modifying Multiple Objects](GLOBAL_UPDATE_SINGLE_OBJECT.md "You can simultaneously update many objects in an application using the Global Updates facility.")