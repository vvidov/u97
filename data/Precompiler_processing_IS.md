[📋 Table of Contents](../toc.md)

---

# Proc: Precompiler Directives and Compile-Time Constants

Precompiler directives and compile-time constants enable you to produce generalized, reusable Proc code. They allow you to determine the exact composition of the Proc code that will be compiled. 

## Precompiler Directives

  * #define

  * #error

  * #for

  * #if

  * #ifdefined

  * #ifundefined

  * #include

  * #info

  * #pragma

  * #undefine

  * #warning

## Compile-Time Constants

![Note icon](../images/note_icon.gif)Note: These compile-time constants should only be used in components, not in global Proc, because at compile time, global Proc does not have access to the information required to correctly resolve the compile-time constants.

  * <$cmpStateManagedBy>

  * <$componentName>

  * <$componentType>

  * <$entName>

  * <$fieldName>

  * <$libraryName>

  * <$modelName>

  * <$tableName>

  * <$triggerAbbr>

**Related Information**  

[Precompiler Directives](precompilerDirectives.md "Precompiler directives are special Proc instructions that are replaced with actual Proc code during precompilation.")

[Compile-Time Constants](compileTimeConstants.md "Compile-time constants represent object names, property values, Proc expressions, and other values in generalized Proc code. When a component is compiled, the Proc compiler replaces each compile-time constant by the actual value defined for that constant.")