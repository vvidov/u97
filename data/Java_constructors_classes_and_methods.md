[📋 Table of Contents](../toc.md)

---

# Java Call-In API Classes

Java Call-In API classes in the ujci20.jar are the interface between the Java program and Uniface. They marshall the parameters between Uniface operations and Java methods. 

The base class of the API is UnifaceComponent, from which the generated Uniface component classes are derived. Methods of this class correspond to Uniface triggers and operations. Other classes provide methods that enable you to create and remove occurences, retrieve and modify data, handle exceptions, and specify parameters and properties. For details about these methods, see the class descriptions.

Table 1. Java Call-In API ClassesClass | Description  
---|---  
UnifaceComponent |  Base class of the Java Call-in API, from which individual Uniface component classes are derived.   
UnifaceEntity | Used to specify entity parameters from Java. The UnifaceEntity class does the following: 

  * Gets entity information, such as the number of fields and the current number of occurrences 
  * Creates and removes occurrences 
  * Gets data from and sets data in fields of a specific occurrence 

UnifaceOccurrence |  An occurrence data type, this class is a wrapper class around an entity data type, class UnifaceEntity, which holds one occurrence. The methods of the wrapper class guarantee that the embedded entity is always a valid occurrence (it contains one occurrence).   
UnifaceDateTime | Used to specify date and time parameters from Java.  
  
## Uniface Constructors

The following constructor produces a Java file: 

ComponentName (Properties instProp)

  * ComponentName is the Java equivalent of the Uniface components name. For example, MY_MATH becomes MyMath. 

  * instPropinstance properties. The property supported is the Uniface component ID. This property is usually filled by the generated Java file, and is used to compare the version of the generated Java file with the component signature (in the UAR or URR). 

If you want to disable component ID checking (useful during component development), you can specify an empty string as component ID. For example, if the component name is MY_MATH, the class name will be MyMath: 

    // Disable component ID checking for MyMath.
    Properties instProps = new Properties();
    instProps.put ("component_id", "");
    MyMath m = new MyMath(instProps);

The following constructor produces a JavaBean file: 

ComponentNameBean ()