[📋 Table of Contents](../toc.md)

---

# Defining Parameters

Parameters enable you to pass information in and out of operations. You can define parameters by entering Proc code in the appropriate operation, but you can also define parameters through the Signature Editor.

When you define parameters for an operation, the list of parameters must match the number, type, and order of arguments for the operation as used in the activate statement.

To define or edit the parameters of component implementations:

  1. In the Signature Editor, select a parameter and click >> adjacent to the Parameter fields.

![Note icon](../images/note_icon.gif)Note: You cannot define parameters for the ACCEPT or QUIT operations.

The Define Parameter form is displayed. 

  2. Select an existing parameter or click New and enter the parameter name in the Name field.

If the parameter is used in an activate statement, the parameter name can be a component variable, string, field, or entity.

  3. Set the Data Type and Direction properties.

     * If the parameter is a field, component variable, or string, select Basic  and select a Uniface data type from the list.

     * if the parameter is an entity parameter or occurrence, select Entity or Occurrence and enter or select the name of an analyzed application entity. See Corresponding Model and Entity Name for restrictions on these data types

  4. To define a parameter for an implementation, select the required implementation from the list and specify the following parameters:

     * Literal Name

     * Interface

     * Length

     * No. of Occurrencesuse only for entity and occurrence parameters

If you create a new parameter in the Signature Editor, Uniface generates the default name ComponentName_ParameterName to ensure that it is unique.

For Uniface components, you can define operation parameters using the params Proc statement.

**Related Information**  

Parameters

params