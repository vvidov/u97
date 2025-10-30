[📋 Table of Contents](../toc.md)

---

# Precompiler Directives and Compile-Time Constants

Precompiler processing for the Uniface compiler helps to produce generalized, reusable Proc code. Precompiler directives and compile-time constants allow you to determine the exact composition of the Proc code that will be compiled. 

Before the Proc code for a trigger or global Proc is actually compiled, all compile-time constants are replaced with the defined text and all the precompiler directives are replaced by the generated code. The resulting Proc code is then passed to the compiler. At this point, the compile-time constants (global and component) and the directives no longer 'exist' in the compiled object. 

**Subtopics**

  * [Precompiler Directives](precompilerDirectives.md)  
Precompiler directives are special Proc instructions that are replaced with actual Proc code during precompilation.
  * [Compile-Time Constants](compileTimeConstants.md)  
Compile-time constants represent object names, property values, Proc expressions, and other values in generalized Proc code. When a component is compiled, the Proc compiler replaces each compile-time constant by the actual value defined for that constant. 

**Related Information**  

Proc: Precompiler Directives and Compile-Time Constants