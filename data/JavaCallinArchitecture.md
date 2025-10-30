[📋 Table of Contents](../toc.md)

---

# Uniface Call-In Architecture for Java

To call Uniface operations from Java, glue routines interface the desired set of Uniface 3GL routines to Java using a suitable native interface. These glue routines map Java method-calling conventions to C calling standards, and convert Java data types to C, or Uniface, data types.

In the following illustration: 

  * The Application classes and the Uniface components are created by the developer. It is possible to generate Java files that are used by the Application classes. 

  * Activate, the Glue routines, and the Uniface Virtual Machine (VM) are provided by Uniface. 

  * The Java Virtual Machine (JVM) is supplied with the Java development kit you are using. 

Figure 1. Java Call-In Architecture  
![Graphical content.](../images/javacallin.jpg)