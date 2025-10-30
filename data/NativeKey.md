[📋 Table of Contents](../toc.md)

---

# Native Key

Indicates whether to use the key combinations Ctrl+A, Ctrl+F, Ctrl+H, Ctrl+Z and Ctrl+Y activate the native Windows functions Select All, Find, Replace, Undo, and Redo, respectively.

Attribute |  Value  
---|---  
Physical Property Name| NativeKey  
Property Type| boolean  
Dynamic?| No  
Default value| True  
  
## Description

In Uniface, Ctrl+A, Ctrl+H, and Ctrl+Z are mapped to the ^Accept , ^Help, and ^Zoom structure editor functions, so if this property is set to True, the Uniface functions are not executed. If you prefer to have these key combinations invoke Uniface functions, set this property to False.

## Applies To

Rich Edit Box