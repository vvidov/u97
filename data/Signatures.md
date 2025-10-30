[📋 Table of Contents](../toc.md)

---

# Signatures 

A Uniface signature describes the remote interface of a component. The interface enables other components to address the component without knowing anything about the implementation. This allows components of different origin to communicate through their respective interfaces. 

A signature contains the following elements: 

  * Component name 

  * List of all operations available within the component 

  * List of parameters for each operation, including their data type 

  * Optional documentation about the use of the component, including pre- and post-conditions and return values, and keywords

For Uniface components, a signature is automatically generated when the component is compiled. 

For non-Uniface components that you want to add to your Uniface environment, you can create signatures manually using the Signature Editor. 

For Uniface components, signatures are automatically created when the component is compiled. Signatures for entity-level operations (defined in the Collection Operations and Occurrence Operations triggers of the entity) must be explicitly compiled (using the /ceo switch). 

At runtime, Uniface uses the signature to: 

  * Ensure that a component with the specified operation and parameters exists before activating itwhen Uniface encounters an activate statement, it checks the signature before activating the operation

  * Provide a unique component identifierthe signature contains a unique ID which is also present in the component itself. Both are compared before a component is activated. This is a security mechanism. 

  * Describe non-Uniface componentsUniface can find the API of a non-Uniface component in its signature. This makes it possible to activate these components. 

When compiled, component signatures may be stored as files (\sig\ComponentName.sig ) or in Repository tables, or in URR files. At runtime, they are usually deployed in UAR or URR files.

**Subtopics**

  * [Component Implementations](Component_implementations.md)  
A component implementation defines the technology used to deploy it. Each component can have one or more implementations, making it possible for users to choose the implementation they want to use when the application is deployed. The component signature defines the implementations a component has.
  * [Operations](operations.md)  
Operations are Proc modules that are defined using the operation Proc statement. In addition, the Execute, Accept, and Quit triggers of a component are treated as the default operations of a component.
  * [Parameters](Parameters.md)  
Parameters are values that are passed into or out of an operation. 
  * [Keywords](Keywords_1.md)  
Keywords are user-defined terms that can be used to categorize and retrieve signatures or implementations.
  * [Defining Signatures](Creating_a_new_signature.md)  
Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components. 

**Related Information**  

[Operations](operations.md "Operations are Proc modules that are defined using the operation Proc statement. In addition, the Execute, Accept, and Quit triggers of a component are treated as the default operations of a component.")

[Parameters](Parameters.md "Parameters are values that are passed into or out of an operation.")

[Keywords](Keywords_1.md "Keywords are user-defined terms that can be used to categorize and retrieve signatures or implementations.")

Signature Editor

[Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")