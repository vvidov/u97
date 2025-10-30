[📋 Table of Contents](../toc.md)

---

# Define Relationship

Define relationships between entities. 

Specify the one and many entities and define a foreign key in the many entity. A foreign key is a non-unique field that always contains a value corresponding to a unique key in the one entity. You can define a relationship between entities in the same application model or between entities in different application models (intermodel relationships). 

## Fields

  * One Entityname of the one entity in the relationship 

  * [Many Entity](UMANYENTITY_ManyEntity.md "Reference to the many entity in the one-to-many relationship.")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Key](Key_UCKEY.md "Type of key; one of Primary, Candidate. or Index")

  * [Foreign Key](UFOREIGNKEYFIELD_FKField.md "Fields used as the foreign key in the many entity of the current relationship.")

  * Many Entity ModelApplication model to which the many entity in the one-to-many relationship belongs. This field is read-only. 

  * Delete Constraint

  * Index on Foreign Key

  * Use Referential Integrity?

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")

  * [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface") of Relationship

## How to

  * [Defining Relationships](Define_a_relationship.md "Before defining a relationship, ensure that you have defined the fields and keys that will be used in the relationship.")