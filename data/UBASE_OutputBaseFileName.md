[📋 Table of Contents](../toc.md)

---

# Output Base File Name

Name of the output (.c) file.

Attribute | Value  
---|---  
Physical Property Name| UBASE  
Property Type| single-line string  
  
## Description

If nothing is entered, the default name generated is uo_ComponentName.c. A component name can be up to 16 characters in length. If your operating system does not support 16-character file names, you must specify a compatible file name. 

To generate the output file that contains the stub code for the C component, compile the component from the command line using the /sto switch. The output file includes the specified header files, the C service and operation definitions, and context pointers, if they were specified in the operation definition. 

**Related Information**  

[/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")