[📋 Table of Contents](../toc.md)

---

# Defining COM Components

To define COM components, make the appropriate definitions in the Signature Editor.

  1. Within the Signature Editor, define a component with COM as its Implementation. 

See [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.").

  2. Specify the information about the components operations and their parameters.

  3. In the Define COM Properties form, specify the ProgID or [CLSID](CLSID.md "Internal class ID of the ProgID") of the COM object that implements the service.

  4. In the Define Parameter form, specify the parameter attributes for each operation. 

Pay particular attention to the Basic Data Type setting. The availability of other fields, such as Interface or Literal Name, depends on the data type for the particular parameter.

The value of the Literal Name field is stored in the COM Interface DD when it is created, and is available to COM applications that use these services. A Uniface occurrence is mapped to COMs ADOR.Recordset type with a single or number of occurrences.

If you want to map a COM data type to a Uniface data type, you should select the appropriate Interface from the drop-down list:

     * If you want to pass a number of occurrences of an entity to a COM service, you should define the parameter as having data type Entity.

     * If you need to pass a single occurrence of an entity as a parameter to a COM service, select the Occurrence data type for the parameter.

**Related Information**  

[COM and Uniface Parameter Data Types](COM_and_UNIFACE_parameter_data_types.md "Converting Uniface parameter data types to and from the COM environment has both a static and dynamic nature. When you export a COM Interface DLL, the data types of the signature definitions must be matched to the appropriate COM types, taking into account the users implementation selections. At runtime, both Uniface and COM allow the user to pass variants for parameters, so the connector can dynamically convert data types, within reason.")