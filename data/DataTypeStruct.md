[📋 Table of Contents](../toc.md)

---

# struct

Uniface data type containing an ordered collection of references to one or more Struct nodes. 

{byRef} | {byVal} structParameterName : Direction

struct VariableName

## Qualifiers

  * byRefthe Struct is passed _by reference_ , so only a memory pointer is passed, not the actual data, which is already available in memory. 

  * byValthe data is passed _by Value_ , so a copy of the Struct is created and then passed. 

## Use

Allowed for non-database fields, local variables, component variables, global variables, and general variables, and for parameters in Proc entries and partner operations.

The byRef and byVal qualifiers are only applicable for parameters. They specify how Structs are passed back and forth. They are not allowed for variables of any kind.

## Description

The struct data type is used for complex data that is typically represented as a tree-like structure consisting of nodes (sub-trees or branches) and leaves (data values). It is intended for data manipulation rather than storing data, so it is available only for variables (local, component, global and general) and parameters, but not for fields. 

For more information, see Struct Variables and Struct Parameters.

**Related Information**  

Structs