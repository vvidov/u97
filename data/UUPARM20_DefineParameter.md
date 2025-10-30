[📋 Table of Contents](../toc.md)

---

# Define Parameter

Define or edit a parameter definition for the current operation. 

A parameter can be a field, component variable, named parameter, an entity (for example, the model entity painted on the component), or an occurrence parameter. 

The Details section shows the specification details for the parameter. The Details of Implementation section enables you provide implementation-specific information for the parameter. 

Use the New and Delete buttons to add or remove parameters from the list. Use the Up and Down buttons to change the order of parameters in the list. The parameters for an operation are read from first to last. 

## Fields

  * [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * [Direction](UDIREC_Direction.md "Direction in which the parameter is passed.")

  * Data Type: Basic Data Type

For Entity or Occurrence, see [Corresponding Model and Entity Name](UPREFENTITY_EntityReference.md "Entity to use if the parameter's data type is Entity or Occurrence.")

  * [Classification](UHINTERFACE_Classification.md "Interface definition for a component field, component variable, or operation parameter with Data Type Handle or XMLStream")

  * [Implementations](UImplementations.md "Lists the implementations that have been selected for the component, and indicates the default implementation.")

  * [Interface](Interface.md "The selections available in this list are affected by the selected data type. Only relevant interface properties for the selected data type are displayed. Fixed-length interface properties are not enabled \(dimmed\).")

  * [Literal Name](ULITPARMNAM_LiteralName.md "Literal name of the parameter")

  * [Length](UIPLENGTH_Length.md "Length of the string for parameter data types")

  * [No. of Occurrences](UARRAYSIZ_NumberOccurrences.md "Number of occurrences allowed.")

## How to

  * [Defining Parameters](Define_parameters.md "Parameters enable you to pass information in and out of operations. You can define parameters by entering Proc code in the appropriate operation, but you can also define parameters through the Signature Editor.")