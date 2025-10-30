[📋 Table of Contents](../toc.md)

---

# Java Call-in API

The Java Call-In API allows Java applications to access Uniface components through the URB. 

This API allows Java applications to call the operations of a Uniface component using _glue routines_ that map Java method-calling conventions to C calling standards, and convert Java data types to C, or Uniface, data types. 

Uniface can generate Java code based on signature information. The Proc compiler automatically creates signatures for Uniface components that you can use without modification, or you can modify existing signatures using the Signature Editor. The generated Java code exposes the Uniface components signature to Java as classes, with methods corresponding to the components operations. 

## Configuration Manager

The Java Call-In API includes a Configuration Manager, which manages the Uniface environment within which the Uniface component runs. It provides property look-up facilities and allows you to set properties on Uniface components in your Java applications. 

The ConfigManagerBean is a wrapper for the Configuration Manager, which exposes the Configuration Managers properties. The ConfigManagerBean allows you to specify items such as the Java call handler, the .ini and .asn files to be used, and the working directory to run in. 

## RMI Server

The Java Call-In API also supports remote method invocation (RMI), and provides a simple RMI server to handle remove invocations from other Java programs and servlets. You can specify that RMI server as the Java call handler instead of the Uniface VM or Java VM by setting the handler property on the ConfigManagerBean. 

## API Classes

The Java classes that make up the Java API are located in the package com.compuware.uniface, which is located in the ujci20.jar file located in the bin subdirectory of your Uniface installation. To use these classes in a Java call-in application, they must be imported into the call-in application.

These classes are the interface between the Java program and Uniface. They marshall the parameters between Uniface operations and Java methods. From the perspective of the Java program, these classes make Uniface components appear as Java objects. 

The package also contains the exception handlers UnifaceException.class, NoSuchOperationException.class , and NoSuchInstanceException.class . These exception classes provide error handling for your Java applications. 

**Subtopics**

  * Use the Java Call-In API  
You can use the Java Call-In API to call the operations of a Uniface component from your Java application. A Configuration Manager is also provided in the API. It provides property look-up facilities and allows you to set properties in your Java applications.
  * Java Call-In API Classes  
Java Call-In API classes in the ujci20.jar are the interface between the Java program and Uniface. They marshall the parameters between Uniface operations and Java methods. 
  * Setting Java Properties  
The Configuration Manager provided with the Java Call-In API provides property look-up facilities and allows you to set properties in your Java applications. You can set properties from the command line,with a properties file, or using the putProp method of the Configuration Manager. The ConfigManagerBean exposes the Configuration Managers properties so that you can set and look up the properties of the Configuration Manager and the API. 
  * [Java Call Handlers](JavaCallHandlers.md)  
Uniface supports several Java call handlers to handle calls to Uniface components. By default, it uses the Uniface VM, but you can use the Configuration Manager to specify that the Java VM or Uniface RMI Server should be used instead.
  * [Java Call-In Exceptions](JavaCallinExceptions.md)  

  * [Data Type Mapping Between Uniface and Java](JavaDataTypeConversions.md)  
Data type conversions are all handled by Uniface and the Uniface*.class files included in the ujci20.jar file. There are no specific implementation details. 
  * Mapping Java Methods to Uniface Operations  

  * Remote Method Invocation  
Uniface provides a simple generic RMI server application which serves Java components through the activate interface as part of its Java Call-In API. 
  * [Java Applet Support](Java_applet_support_Concept.md)  
A Uniface component can also be activated from an applet in an HTML page. Because of applet security restrictions, applets are not allowed to access properties; applets that call in to Uniface must go through the RMI handler. That means an RMI server has to be started, which will start Uniface, before the applets can access Uniface. 

**Related Information**  

Implementing Java Call-in

APIs: Java Call-In Classes and Methods