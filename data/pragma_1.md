[📋 Table of Contents](../toc.md)

---

# #pragma 

Provides a specific instruction to the compiler.

#pragma fsyntaxoverride

## Parameters

fsyntaxoverrideinstructs the compiler to allow the field syntax in a subtype entity to override that defined in its supertype.

## Use

Allowed in all Uniface component types.

## fsyntaxoverride

When a supertype entity specifies a field syntax of MAN (mandatory), it is not possible to change this in its subtype entities, or in components that use the subtype entities. This _was_ possible prior to Uniface 9.6.01. If this change in behavior causes problems, it is possible to revert to the old behavior by using the directive #pragma fsyntaxoverride. 

![Note icon](../images/note_icon.gif)Note: Although this directive can be set in any trigger, it is strongly recommended that you set it in the Defines trigger of the component. This ensures that all items in the component use this setting during compilation.

When the #pragma fsyntaxoverride is present, and the field syntax of the subtype entity differs from the supertype, the component can be compiled but a compiler warning is issued and is returned in $procreturncontext (after $ude ("compile")):

1024 warning: Field syntax for field is overwritten on component level because fsyntaxoverride pragma is set 

Version |  Change  
---|---  
9.6.05 X502 |  Introduced