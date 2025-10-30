[📋 Table of Contents](../toc.md)

---

# Compile-Time Constants

Compile-time constants represent object names, property values, Proc expressions, and other values in generalized Proc code. When a component is compiled, the Proc compiler replaces each compile-time constant by the actual value defined for that constant. 

Compile-time constants are resolved during compilation, not at runtime. If the value of a global or component constant is changed after a component has been compiled, it has no effect on the component. 

You can use compile-time constants as operands in expressions in Proc code by placing the name of the constant between angle brackets (<>), for example, <OK>. 

## Uniface Compile-Time Constants

Uniface provides a set of predefined compile-time constants that can be used in Proc code to refer to objects and properties, such as a field or entity. For example: <$componentName> and <$entName>. For more information, see Proc: Precompiler Directives and Compile-Time Constants..

![Note icon](../images/note_icon.gif)Note: These constants should only be used in components, not in global Proc, because at compile time, global Proc does not have access to the information required to correctly resolve the compile-time constants.

## User-Defined Compile-Time Constants

You can define your own compile-time constants in any trigger using the precompiler directive #define. If they are already defined, for example, because they are inherited from the component template, they can be undefined using the precompiler directive #undefine. 

To define global compile-time constants, choose Editors ► Library ► Constants. 

## Scope

The scope of the #define depends on where it occurs: 

  * A #define has object scope if it is defined in the the Defines trigger, that is, it is available for the entire object and its child objects. This is the case for components, entities, and fields. 

For constant references in startup shells, the constant is available in the same trigger where the reference is made.

  * A #define in another trigger has only trigger scope, that is, it is available only inside the trigger in which it appears.

  * A #define in a Proc module (Entry, trigger, or operation) has scope only until the end statement of that Proc module. 

  * A constant (#define) defined twice generates an Info message at compilation time.

## Search Order 

When the precompiler encounters a reference to a compile-time constant, it looks for the constant's definition in the following order:

  * In the same trigger as where it is referenced

  * In the Defines trigger of the object where it is referenced, for example the Defines trigger of a field 

  * In the Defines trigger of an object the object inherits from, for example the Defines trigger of a field in the application model. 

  * In the Defines trigger of a parent object, for example the Defines trigger of the entity if the object is a field

  * In the Defines trigger of the component 

  * In the Defines trigger of the component template

  * In the list of global constant in the component library 

  * If the list of global constant in SYSTEM_LIBRARY 

The library for the form MYFORM is SYSTEM_LIBRARY. The global constants <OK> and <NOTFOUND> have been defined in SYSTEM_LIBRARY. These can be used as follows: 

    ; trigger: Execute
    PK1 = $1
    retrieve/e "CUSTOMER"
    if ( $status = <OK> )
       display
    else
       if ( $status = <NOTFOUND> )
          askmess "<NOTFOUND>: No occurrences for %%$1"
       endif
    endif

If the text for the constant <OK> has been defined as 0 and the expression for <NOTFOUND> is -2, this code is compiled as: 

    ; trigger: Execute
    PK1 = $1
    retrieve/e "CUSTOMER"
    if ( $status = 0 )
       display
    else
       if ( $status = -2 )
          askmess "-2: No occurrences for %%$1"
       endif
    endif

**Related Information**  

Proc: Precompiler Directives and Compile-Time Constants