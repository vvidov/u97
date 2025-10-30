[📋 Table of Contents](../toc.md)

---

# Define Implementation

Define one or more implementations of a component. 

A component cannot have both Uniface and operating system implementations at the same time. However, a component with a Uniface or operating system implementation can also have one or more of the other non-Uniface implementations. 

## Buttons

  * Properties define the call-out properties of any implementation type other than Uniface or Java. 

Call-out is not supported for Java, whereas call-out from one Uniface component to another requires no property settings. For implementations that support both call-in and call-out, such as COM , the call-out mapping is also used as a basis for call-in. 

  * Newadd implementations to the signature. You cannot add two implementations of the same type. 

  * Deletedelete an implementation from the signature. 

![Caution icon](../images/caution_icon.jpg)Caution:

If you delete a Uniface implementation from this list, the corresponding Uniface component is also deleted from the Uniface repository. 

## Fields

  * [Type](Type.md "Implementation types defined or available for the component.")

  * [Default Implementation](Default.md "Indicates the default implementation used at run time.")

  * [Description](Description_UDESCR.md "Brief description of the development object.")

  * [Keywords](Keywords.md "List of keywords associated with the component or implementation.")

  * [Comments](Comments_UCOMMENT.md "Extended description of the development object.")for Uniface component implementations, this field is display-only. 

## How to

  * [Defining Signatures](Creating_a_new_signature.md "Use the Signature Editor to define signatures for non-Uniface components that Uniface must call, or to create modeled components.")

**Related Information**  

[Component Implementations](Component_implementations.md "A component implementation defines the technology used to deploy it. Each component can have one or more implementations, making it possible for users to choose the implementation they want to use when the application is deployed. The component signature defines the implementations a component has.")