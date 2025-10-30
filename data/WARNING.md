[📋 Table of Contents](../toc.md)

---

# #warning

Produce a compiler warning message. 

#warning Text

## Parameters

Textmessage text

## Description

The #warning directive causes the Proc compiler to generate a warning message. The message Text appears in the message frame, and the warning message is added to the total for the module being compiled. 

The following example causes the Proc compiler to generate a warning message if the compile-time constant <MYCONSTANT> has not been defined: 

    #ifundefined MYCONSTANT
       #warning The constant MYCONSTANT has not been defined.
    #endif

**Related Information**  

[#error](error_1.md "Produce a compiler error message.")

[#info](info.md "Produce a compiler information message.")