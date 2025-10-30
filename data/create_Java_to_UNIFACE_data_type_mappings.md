[📋 Table of Contents](../toc.md)

---

# Define Java Implementations for Uniface Components

To define Java implementations of Uniface components, use the Signature Editor to edit the component signature.

Uniface can generate Java code based on signature information. The generated Java code exposes the Uniface components signature to Java as classes. 

The Proc compiler automatically creates signatures for Uniface components. You need to define a Java call-in implementation for each Uniface component you want to use in a Java application. The implementation maps the components and its operations to Java data types and methods. You can use these mappings without modification, or you can modify existing signatures. 

For general information, see Defining Signatures.

To define the Uniface-Java data type mappings: 

  1. Create a Java call-in implementation. 

     1. In the Signature Editor, define a Java call-in implementation for the component.

     2. Click >> to the right of the Implementations field, click New, then select Java Call-in from the list.

  2. Define the component mappings.

     1. In the Signature Editor, click Properties.

     2. In the Define Properties dialog, double-click Java in the Call-in Properties field.

     3. In the Define Java Properties dialog, enter a Class Name (literal component name). 

By default, this is empty. You can enter a case-sensitive component name which, in the generated Java code, is the name of the generated class. If you leave it empty, the Uniface-to-Java name translation occurs during the Java code generation. For example, if the name in the 4GL signature is COMP_ONE, the literal name is CompOne.

  3. Define operation mappings.

     1. In the Signature Editor, select the operation for which you want to define mappings.

     2. Click >> to the right of the Details of ... field.

     3. In the Define Operation dialog, select Java Call-In as the Implementation. Enter a literal operation name and select the Return Value option.

The literal operation name is empty by default. If you leave it empty, the Uniface-to-Java name translation occurs later during the Java code generation. For example, if the operation name in the 4GL signature is OPER_ONE, the literal name is operOne. You can enter a case-sensitive operation name which, in the generated Java code, will be the name of the generated method.

The Return Value option is, by default, set to None (void). The return data type for $status is a Java int.

  4. Define parameter mappings.

     1. In the Signature Editor, select the parameter for which you want to define mappings.

     2. Click >> to the right of the Parameters field. 

     3. In the Define Parameter dialog, select Java Call-In as the Implementation. 

     4. For each basic Java parameter, in the Details of Java call-in enter a Literal Name and the parameters Interface (the data type of the parameter). For an entity parameter, enter the literal parameter name and the number of occurrences.

The literal parameter name is empty by default. If you leave it empty, the Uniface-to-Java name translation occurs during the Java code generation. For example, if the parameter name in the 4GL signature is PARAM_ONE, the literal name is paramOne. You can enter a case-sensitive parameter name.

**Related Information**  

[Component Implementations](Component_implementations.md "A component implementation defines the technology used to deploy it. Each component can have one or more implementations, making it possible for users to choose the implementation they want to use when the application is deployed. The component signature defines the implementations a component has.")