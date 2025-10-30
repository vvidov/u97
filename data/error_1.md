[📋 Table of Contents](../toc.md)

---

# #error

Produce a compiler error message. 

#error Text

## Parameters

Textmessage text

## Description

The directive #error causes the Proc compiler to generate an error message. The message Text appears in the message frame, and the error is added to the total for the module being compiled. 

The following example causes the Proc compiler to generate an error message if the compile-time constant <MYCONSTANT> has not been defined: 

    #ifundefined MYCONSTANT
       #error The constant MYCONSTANT has not been defined.
    #endif

**Related Information**  

#info

#warning