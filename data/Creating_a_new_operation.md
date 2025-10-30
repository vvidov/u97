[📋 Table of Contents](../toc.md)

---

# Defining Component Operations in Signatures

Operations are the interfaces to components. Every component has a set of custom-defined operations. You can define and edit operations for components using the Signature Editor. 

To define an operation in a signature:

  1. From the Signature Editor, click the >> button adjacent to the Details of Operation field. 

The Define Operation form is displayed.

  2. Click New button. 

  3. Enter an OperationName and [Communication Default](Communication_Default.md "Specify whether the component instance runs synchronously or asynchronously.").

For non-Uniface implementations, this name is mapped to the literal name.

  4. If the component is a Uniface component, insert the operation in the appropriate trigger.

     1. Open the Trigger Editor.

In the Component Integration Editor, select the relevant component and choose Component ► Edit.

     2. From the triggers list, choose the trigger in which you want to insert the operation.

     3. Choose Edit ► Insert Operation or Edit ► Insert all Operations. The Proc code for the operation is inserted into the trigger.

  5. Define the other properties of the operation. 

For foreign implementations, specify a case-sensitive name for the operation in the Literal field. Uniface maps the operation name to the literal name. 

For C implementations only, if you create a new operation in the Signature Editor, Uniface generates the default name _ComponentName_OperationName_ to ensure that it is unique.

  6. In the Signature Editor, select the operation you want to delete and click Delete.

**Related Information**  

Operations