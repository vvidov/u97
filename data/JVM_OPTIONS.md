[📋 Table of Contents](../toc.md)

---

# JVM_OPTIONS

Uniface logical for setting options for the Java Virtual Machine used in XSLT transformations. 

JVM_OPTIONS { = } Switch

JVM_OPTIONS { = }-XmxMaxMemorySize

## Arguments

  * Switchvalid Java option; for details see Java documentation.

  * -XmxMaxMemorySizemaximum Java heap size; valid values depend on the specifications of the machine. For example, -Xmx256m allocates a maximum of 256 MB of memory. 

## Defaults

Assignment file: |  Application  
---|---  
Section: |  [[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.")  
Default value: |  none  
  
## Description

![Note icon](../images/note_icon.gif)Note: Java switches are case-sensitive, so ensure that any switch is correctly set.

If you run out of memory when using the XSLT component API, you can set the -Xmx option to increase the amount of memory available to Java. 

     [LOGICALS]
    JVM_OPTIONS = -Xmx512m

**Related Information**  

XMLTRANSFORM