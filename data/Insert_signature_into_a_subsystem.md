[📋 Table of Contents](../toc.md)

---

# Insert Signature into a Subsystem

A Uniface subsystem corresponds to a package in Java. You can group Uniface component signatures into Uniface subsystems using the Component Integration Editor. The Uniface subsystem name is converted during Java code generation into a Java package name. 

For example, the subsystem name MY_PROJECT is converted into the package name my.project.

When a Java class is defined in a package, the .java files and the compiled .class files are put into a subdirectory. For example, if the AVERAGE Java class is defined in package my.project, the Java files are put into a subdirectory called my/project or my\project.

To put a Uniface signature into a subsystem: 

  1. In the Component Integration Editor, choose Subsystem ► New to create a new subsystem. 

Enter a name for the new subsystem, for example, MY_PROJECT.

  2. Move the required signature to the new subsystem.

  3. Compile the global objects in the subsystem, as necessary.

The following line will be created in the generated Java and JavaBean files:
         
         package my.project;

**Related Information**  

Subsystems

[Defining Subsystems](Creating_a_subsystem.md "Use the Component Integration Editor to define subsystems.")