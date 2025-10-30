[📋 Table of Contents](../toc.md)

---

# #ifundefined

Test if a constant has not been defined. 

#ifundefined Constant

... Proc statments and precompiler directives ... 

#endif

## Parameters

Constantcontant name

## Description

The #ifundefined directive can be used to create a block of Proc statements and precompiler directives whenever the constant specified does not already exist. 

In the following code, if the constant <DEBUG_ALLOWED> has not been defined, a compiler information message is generated and a nodebug Proc statement is generated and compiled. 

    #ifundefined DEBUG_ALLOWED
       #info Debugging not enabled.
       nodebug
    #endif

**Related Information**  

[#ifdefined](ifdefined.md "Test if a constant has been defined.")