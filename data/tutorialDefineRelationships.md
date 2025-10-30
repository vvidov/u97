[📋 Table of Contents](../toc.md)

---

# Define Relationships Between Modeled Entities

In this step, we define a relationship between the ORDERS and ORDERLINE entities.

## Before You Begin

This tutorial assumes that you have already defined the entities ORDERS.SALES and ORDERLINE.SALES, and their fields and primary keys. For more information, see [Define the Primary Keys of Entities](tutorialDefineEntityKeys.md "In this step, we define the primary keys of modeled database entities, ORDER and ORDERLINE.").

Uniface supports one-to-many relationships between entities. Relationships are maintained as part of the One Entity.

To define a relationship between the ORDERS and ORDERLINE entities.

  1. In the Define Entity form, select the ORDERS entity and click Relationships ( or choose Go To ► Relationships from the menu).

The Define Relationship form is displayed, with ORDERS selected as the One Entity. 

  2. To select ORDERLINE as the Many Entity, click the `[>>]` button beside Many Entity, and choose ORDERLINE in the Browse Entities dialog.

  3. To select the foreign key field in the ORDERLINE entity, click the `[>>]` button to the left of the Foreign Key field, and select ORDERNUM in as the foreign key field. 

![Choose ORDERNUM as the foreign key](../images/chooseFkORDERLINE.png)

The foreign key field holds the primary key of the related ORDERS entity.

  4. Set the Delete Constraint to Cascading. 

The Delete Constraint determines Uniface behavior when an occurrence of the one entity is deleted and there are related occurrences of the many entity. When set to Restricted, the occurrence can only be deleted if there are no related occurrences of the many entity. 

Setting it to Cascading, ensures that when an ORDERS entity is deleted, its ORDERLINEs are automatically deleted.

![Define Relationship for SALES application model](../images/defeRelationship.png)

  5. Click OK to return to the Define Entity form. 

**Related Information**  

[Relationships](relationships.md "Relationships define associations between one entity and another. Relationship development objects specify the primary or candidate keys to be used in maintaining the association, as well as the delete constraints to be used when deleting occurrences in the related entities.")

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")