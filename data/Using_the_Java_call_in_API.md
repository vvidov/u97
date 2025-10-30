[📋 Table of Contents](../toc.md)

---

# Implementing Java Call-in

  1. Configure Uniface to enable Java call-in, as described in [Configure Java Call-In](configure_UNIFACE_for_Java_call_in.md "A Java program is a collection of compiled Java classes that are executed by a Java Virtual Machine \(JVM\), which is normally delivered as part of the Java Runtime Environment \(JRE\).").

  2. Define Java call-in implementations for the Uniface components you want to call from Java.

You can optionally edit the signatures and organize signatures into subsystems. See [Define Java Implementations for Uniface Components](create_Java_to_UNIFACE_data_type_mappings.md "To define Java implementations of Uniface components, use the Signature Editor to edit the component signature.") and [Insert Signature into a Subsystem](Insert_signature_into_a_subsystem.md "A Uniface subsystem corresponds to a package in Java. You can group Uniface component signatures into Uniface subsystems using the Component Integration Editor. The Uniface subsystem name is converted during Java code generation into a Java package name."). 

  3. Generate and package the Java source files before importing them into your Java development tool. See [Generate and Package Java Files](generate_Java_code_and_jar_files.md "The Java code generator produces a set of files from each component signature. These files must be packaged into a Java archive file \(.jar file\). The .jar file can be imported into a Java development tool, and the JavaBeans integrated into the Java application.").

For descriptions of the generated files, see [Generated Java Class and JavaBean Files](Generated_Java_class_and_JavaBean_files.md "Uniface can generate Java code that exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations.").

  4. Deploy the Uniface-generated Java files. See [Use the Java Call-In API](useJavaCallinAPI.md "You can use the Java Call-In API to call the operations of a Uniface component from your Java application. A Configuration Manager is also provided in the API. It provides property look-up facilities and allows you to set properties in your Java applications.").

Use the Configuration Manager provided with the Java call-in API to set properties in your Java applications.

For more information, see [Setting Java Properties](Java_properties_Concept.md "The Configuration Manager provided with the Java Call-In API provides property look-up facilities and allows you to set properties in your Java applications. You can set properties from the command line,with a properties file, or using the putProp method of the Configuration Manager. The ConfigManagerBean exposes the Configuration Managers properties so that you can set and look up the properties of the Configuration Manager and the API.")

  5. Use the Java Call-In API to set properties in your Java applications.

For more information on the Java classes and methods available for call-in to Uniface, see [Java Call-In API Classes](Java_constructors_classes_and_methods.md "Java Call-In API classes in the ujci20.jar are the interface between the Java program and Uniface. They marshall the parameters between Uniface operations and Java methods.") and [Setting Java Properties](Java_properties_Concept.md "The Configuration Manager provided with the Java Call-In API provides property look-up facilities and allows you to set properties in your Java applications. You can set properties from the command line,with a properties file, or using the putProp method of the Configuration Manager. The ConfigManagerBean exposes the Configuration Managers properties so that you can set and look up the properties of the Configuration Manager and the API.").

For information on mapping Java methods to required Uniface operations, see [Mapping Java Methods to Uniface Operations](Mapping_of_Java_methods_to_UNIFACE_operations.md)

**Subtopics**

  * [Configure Java Call-In](configure_UNIFACE_for_Java_call_in.md)  
A Java program is a collection of compiled Java classes that are executed by a Java Virtual Machine (JVM), which is normally delivered as part of the Java Runtime Environment (JRE). 
  * [Define Java Implementations for Uniface Components](create_Java_to_UNIFACE_data_type_mappings.md)  
To define Java implementations of Uniface components, use the Signature Editor to edit the component signature.
  * [Insert Signature into a Subsystem](Insert_signature_into_a_subsystem.md)  
A Uniface subsystem corresponds to a package in Java. You can group Uniface component signatures into Uniface subsystems using the Component Integration Editor. The Uniface subsystem name is converted during Java code generation into a Java package name. 
  * [Generate and Package Java Files](generate_Java_code_and_jar_files.md)  
The Java code generator produces a set of files from each component signature. These files must be packaged into a Java archive file (.jar file). The .jar file can be imported into a Java development tool, and the JavaBeans integrated into the Java application.
  * [Generated Java Class and JavaBean Files](Generated_Java_class_and_JavaBean_files.md)  
Uniface can generate Java code that exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations. 

**Related Information**  

[Java Call-in API](Java_call_in_API.md "The Java Call-In API allows Java applications to access Uniface components through the URB.")