[📋 Table of Contents](../toc.md)

---

# Keys

Keys provide a mechanism for uniquely identifying occurrences of entities, for maintaining relationships between entities, and for improving data retrieval. Once defined in the model, Uniface can automatically handle all processing related to referential integrity, locking, and foreign key transport.

Uniface recognizes and enables you to define development objects for the following types of key:

  * Primary keyuniquely identifies an occurrence and can consist of one or more fields. An entity can have only one primary key. Uniface always validates primary keys and does not allow them to be edited. 

  * Candidate keysalso uniquely identify an occurrence and can consist of one or more fields. These may be a unique combination of fields other than the primary key. Candidate keys can enforce a unique property for a field or collection of fields. By default, Uniface validates candidate fields, but this can be changed in the definition.

Entities can have more than one candidate key, because there is often more than one unique field in an entity. Although you can use a candidate key as the foreign key when defining a relationship, it is recommended that you use the primary key.

  * Index keysidentifies a field or fields used to index occurrences. An index is a separate file, internally managed by Uniface, containing all the values of one or more fields in an entity, sorted in an alphabetical or numeric order. Indexes improve performance when searching for the required data in a database. You can make Uniface manage indexes on any field, or collection of fields, by defining the fields concerned as index keys in the application model. Uniface does not apply specific validation checks to indexes. 

Generally, all keys are indexed, but you can also define an index key for any other field or collection of fields in your application model. It is good practice to create an index for fields in the database that you might be using on a regular basis. For example in an application where you might search for a customer name on a regular basis, it is a good idea to create an index for the name field.

  * Foreign keyidentifies a field, or combination of fields, in a many entity that matches the primary key or candidate key of a one entity.

**Subtopics**

  * [Defining Keys for Modeled Entities](definingKeys.md)  
You need to define the primary keys of entities before you can define the relationships. You can optionally define candidate keys.

**Related Information**  

Primary and Candidate Keys