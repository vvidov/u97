[📋 Table of Contents](../toc.md)

---

# Defining Signatures

Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components. 

To define component signatures: 

  1. Start the Signature Editor. You can one of the following 

     * In the Start Page, choose Integration, then click the link for the Signature Editor. 

     * Choose Editors ► Signature, then select or enter a component name.

     * In the Component Integration Editor, select a component, right-click and choose Signature.

The Signature Editor is displayed containing the signature details of the selected component.

  2. Choose File ► New. 

  3. Enter a valid Name and optional Description for the new component.

  4. Optionally, choose one or more implementation types and click OK. For more information, see Define a Component Implementation.

If you do not choose an implementation, a modeled component is created. You can define an implementation for a modeled component in the Signature Editor at a later stage. 

The signature details of the new component now appear in the  Signature Editor.

  5. Optionally, define and apply keywords and Comments. For more information, see Define and Apply Keywords.

  6. If the component is to be used for COM or Java call-in, click Properties to define additional signature properties.

Double-click a specific implementation type to set its properties. For information on specific properties, press F1.

  7. If the signature describes a non-Uniface component for call-out, you may need to define the component operations and its parameters. For more information, see [Defining Component Operations in Signatures](Creating_a_new_operation.md) and Defining Parameters..

  8. Compile the signature. Do any of the following:

     * Choose File ► Compile Signature.

     * Close a new signature you have just created.

     * Close a signature you have modified, and open another component signature.

     * Add or modify operations or parameters, or properties of operations or parameters. This includes changes to operation and parameter properties in secondary windows.

     * Modify the communication default.

Compiling a signature generates the signature descriptors and stores them in ULANA.DICT. 

**Subtopics**

  * Define a Component Implementation  
Each component can have one or more implementations. 
  * [Choosing a Default Implementation](Choosing_a_default_implementation.md)  

  * [Defining Component Operations in Signatures](Creating_a_new_operation.md)  

  * Defining Parameters  
Parameters enable you to pass information in and out of operations. You can define parameters by entering Proc code in the appropriate operation, but you can also define parameters through the Signature Editor.
  * Define and Apply Keywords  
Define keywords if you want to be able to search for signatures or implementations on the basis of keywords.

**Related Information**  

Signatures