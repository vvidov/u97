[📋 Table of Contents](../toc.md)

---

# #if

Generate Proc code conditionally. 

#if (Expression 1)

... Proc statements and precompiler directives

{#elseif (Expression 2)

... Proc statements and precompiler directives ... 

... } 

{#else

... Proc statements and precompiler directives ... } 

#endif

## Parameters

Expressionlogical expression that evaluates to true or false

## Description

The #if directive generates Proc code conditionally based on the results of logical expressions. Each Expression is evaluated in sequence, beginning with the one with the #if statement. 

The Expression can contain one or more of the relational operators, = (equal to) or != (not equal to), in combination with the logical operators & (and), and | (or). Parenthesis can be used to create nested expressions.

The following example adds a debug statement to the Proc code being compiled if the constant <DEBUGGING> is defined as 1: 

    #ifdefined DEBUGGING
       #if (<DEBUGGING>=1)
          debug
       #endif
    #endif

  * If the constant <DEBUGGING> is not defined, no further code is generated. 

  * If the constant <DEBUGGING> is defined as 0, the #if  directive is generated as follows: 
        
        #if (1=0)
           debug
        #endif

In this case, no Proc code is generated. 

  * If the constant <DEBUGGING> is defined as 1, the #if  directive is generated as follows: 
        
        #if (1=1)
           debug
        #endif

In this case, the following Proc statement is compiled: 
        
        debug