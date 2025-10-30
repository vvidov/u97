[📋 Table of Contents](../toc.md)

---

# Include File Name

Name of the header (.h) file for the C component. 

Attribute | Value  
---|---  
Physical Property Name| UINCL  
Property Type| single-line string  
  
## Description

If nothing is entered, the default name uo_ComponentName.h is generated. This field is case-sensitive. 

To generate the header file and vector tables that contain the stub code for the C component, compile the component from the command line using the /sto switch. 

**Related Information**  

[/sto](sto.md "Export interface definitions to integrate call-in from various types of middleware, or generate Java files for Java call-in, or generate C call-out stub code.")