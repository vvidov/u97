[📋 Table of Contents](../toc.md)

---

# #undefine

Undefine a constant 

#undefine Constant

## Parameters

Constantconstant name

## Description

The #undefine directive undefines the specified constant, making it unavailable during compilation for the current scope of the trigger.

You can use #undefine to undefine a constant inherited from another object, for example, the application model or a component template.

The following example undefines the constant MYCONSTANT, resulting in a warning during compilation if MYCONSTANT exists: 

    #undefine MYCONSTANT
    #ifdefined MYCONSTANT
       #warning Constant MYCONSTANT exists
    #endif

After compilation, no message will be generated.

**Related Information**  

[#define](define.md "Define a constant name and value.")

[#ifdefined](ifdefined.md "Test if a constant has been defined.")

[#ifundefined](ifundefined.md "Test if a constant has not been defined.")