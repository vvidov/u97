[📋 Table of Contents](../toc.md)

---

# Classification

Interface definition for a component field, component variable, or operation parameter with Data Type Handle or XMLStream

Attribute | Value  
---|---  
Physical Property Name| UHINTERFACE  
Property Type| single-line string  
Dynamic?| No  
Default value| None  
  
## Description

If theData Type is XMLStream, specify the DTD for the data contents. 

If theData Type is Handle, specify the component signature that the handle points to. 

## Applies to

  * [Fields](fields.md "Fields belong to entities and represent the columns of a database table. The field definitions enable you to define properties such as the data type and field length. In addition, you can define non-database requirements, such as the default user interface.")

  * [Component Variables](COMPONENT_VARIABLES.md "Component variables are temporary, named data storage areas for a component. They are available to all Proc code in the component.")

  * [Parameters](Parameters.md "Parameters are values that are passed into or out of an operation.")