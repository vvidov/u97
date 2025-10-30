[📋 Table of Contents](../toc.md)

---

# Generate and Package Java Files

The Java code generator produces a set of files from each component signature. These files must be packaged into a Java archive file (.jar file). The .jar file can be imported into a Java development tool, and the JavaBeans integrated into the Java application.

To generated, compile, and package Java files:

  1. Generate Java source files and a batch file for compiling and archiving the Java code using the `/sto /lan=java` command line switch.

For more information on the syntax and options for this switch, see /sto

For descriptions of the generated files, see [Generated Java Class and JavaBean Files](Generated_Java_class_and_JavaBean_files.md "Uniface can generate Java code that exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations.")

For example:

     * Generate Java code for a single component signature:
           
           /sto /lan=jav MyJavaBatchFile MYSignature

     * Generate Java code for the component signatures comp1 and comp2:
           
           /sto /lan=jav MyJavaBatchFile comp1 comp2

     * Generate Java code from component signatures in subsystems sub1 and sub2:
           
           /sto /lan=jav /sub MyJavaBatchFile sub1 sub2

     * Generate Java code from component signatures in the Default subsystem and in subsystems subs1 and subs2:
           
           /sto /lan=jav /sub /dfs MyJavaBatchFile subs1 subs2

  2. Run the generated .bat to create the .jar file.

![Note icon](../images/note_icon.gif)Note: The .bat file is dependent only on the PATH environment variable setting (it needs a path to the Java compiler and to the jar program). The .bat file is not dependent on the CLASSPATH setting.

For example, the Average.bat file generates the Average.jar file.

  3. Import the generated .jar file into your Java development tool. 

## What to Do Next

Before you can import the generated JavaBean, import the ConfigManagerBean, which is contained in the ujci20.jar file, located in the Uniface \bin directory.