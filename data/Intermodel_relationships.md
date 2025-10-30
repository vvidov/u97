[📋 Table of Contents](../toc.md)

---

# Intermodel Relationships

Intermodel relationships can exist between entities in different application models. They behave as though they are owned by the many entity. This means that when you carry out an operation on the many entity, this also directly affects the intermodel relationship.

You cannot delete the one entity or the one model for which an intermodel relationship exists. To delete the relationship, delete the many entity and the many model. 

When creating intermodel relationships:

  * Define intermodel relationships _only_ when referential integrity is handled by Uniface. You cannot use the Create Script utility for intermodel relationships. 

  * Limit the number of intermodel relationships. 

If you export or import Repository objects for application models or entities involved in an intermodel relationship, ensure that both sides of the relationship are included. If not, the resulting relationship will be incomplete. The same applies to loading and unloading CASE definitions.

**Related Information**  

Relationships