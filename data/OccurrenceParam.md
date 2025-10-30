[📋 Table of Contents](../toc.md)

---

# occurrence

Uniface data type for use in parameters.

params

   occurrence EntityName{.ModelName} : Direction

endparams

## Use

Use in params blocks definitions to define the data type of a parameter. 

Occurrence parameters cannot be used in entries (global or local Proc modules) and in global Procs.

## Description

An occurrence parameter transfers the current occurrence of the specified entity from one component to another component. For more information, see [Entity and Occurrence Parameters](params_3A94DCD5FB87EC418C514F17F71A1AEE.html#reference_3A94DCD5FB87EC418C514F17F71A1AEE__section_4DBA24EBE45D5EB18AE0F6F4CD7BFD4F).

**Related Information**  

[Entities](entities.md "An entity defines a logical data aggregation. It usually represents a relational database table, although it is possible to define non-database entities for transient application data. If you define your model correctly, Uniface manages the data according to the relational model, regardless of the DBMS you use.")

params