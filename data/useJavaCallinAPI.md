[📋 Table of Contents](../toc.md)

---

# Use the Java Call-In API

You can use the Java Call-In API to call the operations of a Uniface component from your Java application. A Configuration Manager is also provided in the API. It provides property look-up facilities and allows you to set properties in your Java applications.

The Java classes that make up the Java call-in are located in the package com.compuware.uniface, which is located in UnifaceInstallDir\common\bin\ujci20.jar.

To use the Java Call-In API:

  1. Import the Java classes of the Java Call-In API into each Java call-in application:
         
         import com.compuware.uniface.*;

  2. Import the .jar files containing the generated Java code for the Uniface components into your Java development tool.

These files were created in the previous step, [Generate and Package Java Files](generate_Java_code_and_jar_files.md "The Java code generator produces a set of files from each component signature. These files must be packaged into a Java archive file \(.jar file\). The .jar file can be imported into a Java development tool, and the JavaBeans integrated into the Java application.").

  3. Use the ConfigManager class provided with the Java Call-In API to set properties in your Java applications. 

For more information, see [Setting Java Properties](Java_properties_Concept.md "The Configuration Manager provided with the Java Call-In API provides property look-up facilities and allows you to set properties in your Java applications. You can set properties from the command line,with a properties file, or using the putProp method of the Configuration Manager. The ConfigManagerBean exposes the Configuration Managers properties so that you can set and look up the properties of the Configuration Manager and the API.").

  4. Use the [ConfigManagerBean](ConfigManagerBean.md "Use the ConfigurationManagerBean to specify the properties of the Uniface environment within which the Uniface component runs.") to specify or look up the properties of the Uniface environment in which the Uniface component runs or to configure the RMI Server. 

For example, you can specify the Java VM as the Java call handler, specify the assignment and initialization files to use, or set command line switches. 

  5. Use the methods available in the UnifaceComponent class to call operations on Uniface components, create and delete occurrences, retrieve and modify data, and so on.

For more information, see [Java Call-In API Classes](Java_constructors_classes_and_methods.md "Java Call-In API classes in the ujci20.jar are the interface between the Java program and Uniface. They marshall the parameters between Uniface operations and Java methods.") and [Mapping Java Methods to Uniface Operations](Mapping_of_Java_methods_to_UNIFACE_operations.md).

**Related Information**  

[Java Call-in API](Java_call_in_API.md "The Java Call-In API allows Java applications to access Uniface components through the URB.")