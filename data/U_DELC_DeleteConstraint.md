[📋 Table of Contents](../toc.md)

---

# Delete Constraint

Defines Uniface behavior when an occurrence of the one entity is deleted and there are related occurrences of the many entity available in the component data structure.

Attribute | Value  
---|---  
Physical Property Name| U_DELC  
Property Type| choice  
Value | Representation | Description  
---|---|---  
RES| Restricted|  Uniface prevents you from deleting an occurrence in the one entity, if the many entity contains occurrences with a matching foreign key. You can only delete an occurrence in the one entity when there is no matching foreign key in the many entity.   
CAS| Cascading|  If you delete the primary key value in the one entity, Uniface automatically cascades the delete to remove all occurrences with matching foreign keys in the many entity.   
NUL| Nullify|  If you delete an occurrence in the one entity for which occurrences exist with a matching foreign key in the many entity, Uniface sets the foreign key to NULL in the matching occurrences of the many entity before deleting the primary key in the one entity.   
  
**Related Information**  

[Referential Integrity](Referential_integrity_1.md "Referential integrity is a standard feature of relational database design that prevents users or applications from entering inconsistent data. Most relational databases have referential integrity rules that you can apply when you create a relationship between tables.")

[Relationships](relationships.md "Relationships define associations between one entity and another. Relationship development objects specify the primary or candidate keys to be used in maintaining the association, as well as the delete constraints to be used when deleting occurrences in the related entities.")