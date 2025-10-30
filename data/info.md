[📋 Table of Contents](../toc.md)

---

# #info

Produce a compiler information message. 

#info Text

## Parameters

Textcompiler message text

## Description

The #info directive causes the Proc compiler to generate an information message. The message Text appears in the message frame, and the information message is added to the total for the module being compiled. 

The following example causes the Proc compiler to generate an information message if the compile-time constant <MYCONSTANT> has not been defined: 

    #ifundefined MYCONSTANT
       #info The constant MYCONSTANT has not been defined.
    #endif

**Related Information**  

[#error](error_1.md "Produce a compiler error message.")

#warning