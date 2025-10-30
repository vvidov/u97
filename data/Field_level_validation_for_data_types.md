[📋 Table of Contents](../toc.md)

---

# Declarative Validation for Data Types

Field-level declarative validation includes checking matching data types. This constraint is applied more strictly at a declarative level than at a procedural level.

For example, if "ABC" is entered in a date field, declarative validation fails. 

If data is assigned to a field in Proc, Uniface carries out implicit type conversion whenever possible. Declarative validation on matching data types does not fail if the type conversion succeeds. For example, when the string "ABC" is assigned to a date field in Proc, Uniface converts the string to NULL and validation succeeds. 

Uniface has a large number of data types. These types are descriptive and type conversion is strongly supported. This is because Uniface applications are operating system and database independant, so the actual storage format of data can vary between environments. Internally, Uniface manipulates all data in its own internal format. 

**Related Information**  

Implicit Type Conversion