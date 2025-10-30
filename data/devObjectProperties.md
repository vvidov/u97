[📋 Table of Contents](../toc.md)

---

# Development Object Properties

You can view the description of a specific property the selecting it in the Define Properties form and pressing F1.

Each description of a development object property consists of:

  * Property name (as it appears in the Uniface Development Environment) 

  * Short description of the property and what it is used for

  * Table listing standard information about the property, including its physical name, type, and default value (if any)

  * List of valid values (if the property type is choice)

  * Description of the property. This may include information that is specific to particular objects.

## Basic Property Information

  * Physical property namename used to reference the property in Proc. Usually, this corresponds to a column name in the Repository table where the definition is stored. In the case of widget properties, HTML control properties, and implementation properties, the information is stored as a list table column.

  * Property typetype of value the property can contain, such as choice, boolean, or object. 

  * Dynamicindicates whether the property can be changed at runtime.

  * Default valueindicates the default value, if any, if the property is not explicitly set.