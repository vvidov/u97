[📋 Table of Contents](../toc.md)

---

# Declarative Validation 

In declarative validation, Uniface checks the data against constraints in object definitions, such as the data type and field syntax. Uniface always checks declarative constraints before procedural constraints.

Most declarative constraints are at field level and are defined by the following: 

  * Data type of the fieldfor example, the Numeric data type prevents the user entering non-numeric characters 

  * Field syntax definition 

  * Restrictions imposed by the current ValRep defined for the field 

Field-level declarative validation includes checking matching data types. For example, when a string is entered in a date field, declarative validation will fail. If data is assigned to a field in Proc, Uniface carries out implicit type conversion whenever possible. Declarative validation on matching data types does not fail if the type conversion succeeds. For example, when the string "ABC" is assigned to a date field in Proc, Uniface will convert the string to NULL and validation succeeds.

At entity level, declarative validation constraints are defined by specifying a minimum or maximum number of occurrences for the entity, or defining a compound key. (New or modified keys must be complete.) 

**Subtopics**

  * Declarative Validation for Data Types  
Field-level declarative validation includes checking matching data types. This constraint is applied more strictly at a declarative level than at a procedural level.
  * [Declarative Constraints at Entity Level](Declarative_constraints_at_entity_level.md)