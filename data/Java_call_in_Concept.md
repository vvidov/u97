[📋 Table of Contents](../toc.md)

---

# Java Call-In

Uniface provides a Java interface that allows Java applications to call the operations of a Uniface component. The Uniface Java call-in functionality is currently available only on Microsoft Windows platforms. 

Uniface support for call-in from Java applications includes the following:

  * Java call-in implementations for Uniface componentsUniface component signatures can specify Java call-in implementation that maps Uniface component operations and parameters to Java methods and arguments.

  * Java file generationthe /sto command line switch can generate Java classes for Uniface components. These classes enable Java applications to treat Uniface components as Java classes 

  * Java Call-In APIthe API enables Java applications to access Uniface components via classes, constructors, and methods. It includes a Configuration Manager that manages the Uniface environment within which the Uniface component runs.

  * RMI supportUniface provides a simple generic RMI server application which serves Java components through the activate interface. This enables Uniface to support call-in from Java applets. 

## Requirements

The Uniface Java call-in functionality is available only on Microsoft Windows platforms. 

You must use Sun Microsystems Java Developer Kit (JDK) v1.3 or higher. The Microsoft Java SDK is not supported.

**Subtopics**

  * [Uniface Call-In Architecture for Java](JavaCallinArchitecture.md)  
To call Uniface operations from Java, glue routines interface the desired set of Uniface 3GL routines to Java using a suitable native interface. These glue routines map Java method-calling conventions to C calling standards, and convert Java data types to C, or Uniface, data types.
  * Implementing Java Call-in  

  * [Java Call-in API](Java_call_in_API.md)  
The Java Call-In API allows Java applications to access Uniface components through the URB. 

**Related Information**  

APIs: Java Call-In Classes and Methods