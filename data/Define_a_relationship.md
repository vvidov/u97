[📋 Table of Contents](../toc.md)

---

# Defining Relationships

Before defining a relationship, ensure that you have defined the fields and keys that will be used in the relationship.

![Note icon](../images/note_icon.gif)Note: If you define more than eight relationships for an entity, each relationship using a different key (primary and candidate), Uniface does not recognize the candidate keys used in all relationships after the eighth definition. Instead, it uses the primary key for all subsequent relationships.

To define a relationship between two entities:

  1. In the many entity, define a field with the same name and properties as a unique key field in the one entity. (Or define several fields that together uniquely identify the one entity.) Use this field as the foreign key definition of the many entity. 

  2. Select the entity assigned as the one entity in the relationship. Click Relationships and then click New.

  3. Select the one and many entities in the relationship using the >> buttons for the One Entity and Many Entity fields. 

![Note icon](../images/note_icon.gif)Note: If you need to define a relationship between entities in different models, define the relationship in the model of the one-entity. When selecting the many entity, In the Browse Model Entity window, you can navigate to the model that contains it by clicking the button for Up one level. 

![Up one level button](../images/upOneLevel.png)
  4. In the Key field, select the key of the one entity you want to transport to the many entity.

The primary key is the default. 

  5. In the Foreign Key, select the foreign key field or fields in the many entity.

  6. Specify the other relationship properties, or other relationships.

**Related Information**  

Intermodel Relationships