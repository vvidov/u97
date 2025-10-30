[📋 Table of Contents](../toc.md)

---

# Use Referential Integrity?

Indicates whether the SQL script files created by the Create Script utility. 

Attribute | Value  
---|---  
Physical Property Name| U_INTEGRITY  
Property Type| boolean  
  
## Description

When compiling the model, if this property is checked, Uniface performs the following checks to ensure the relationship is valid:

  * The one and many entities in the relationship are both stored in the DBMS. If the DBMS Path field on the Define Entity form is set to Not in database, the relationship is not valid.

  * The entities defined in the relationship cannot be defined as included entities.

  * The one entity and the many entity must both have a supertype definition. The supertype name is the name of the table. 

  * The key number specified in the relationship must refer to an existing primary key or candidate key of the one entity.

  * The foreign key fields must be specified in the relationship.

  * The number of fields in the key of the one entity must be equal to the number of foreign key fields specified in the relationship.

  * The key fields of the one entity must all be stored in the database (that is, the Characteristic field in the field definition is set to Database on the Define Field form). The foreign key fields of the many entity must also be stored in the database.

  * For each foreign key in the many entity, the data type and field interface definition must be identical to the corresponding primary key in the one entity. Fields in the foreign key and in the primary key must correspond in exactly the same order.

If any of these checks fail, the relationship cannot be used to generate SQL scripts. 

**Related Information**  

[Ensuring Referential Integrity](ENSURING_REFERENTIAL_INTEGRITY.md "You can ensure the referential integrity of data in Uniface applications by defining constraints in object properties, Proc code, and database scripts.")