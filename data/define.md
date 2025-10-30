[📋 Table of Contents](../toc.md)

---

# #define

Define a constant name and value. 

#define Constant {=} Expression

## Parameters

  * Constantname of the constant

  * Expressionexpression that evaluates to a constant value 

## Description

The #define directive defines a constant name and value. 

You can use constants as operands in expressions in Proc code by placing the name of the constant between angle brackets (<>). When a component is compiled, the Proc compiler replaces each reference to a constant by the expression that has been defined for that constant.

The following example defines a constant MYCONSTANT with the text I'm defined. If the constant exists, the Proc compiler generates a warning with the text of MYCONSTANT: 

     #define MYCONSTANT = I'm defined
    #ifdefined MYCONSTANT
       #warning <MYCONSTANT>
    #endif

This results, after compilation, in the following message in the message frame:

     warning: 1000 - I'm defined

**Related Information**  

#undefine

#ifdefined

#ifundefined