[📋 Table of Contents](../toc.md)

---

# Global Constants

Global constants are named expressions defined in a library. During compilation, Uniface inserts the value of the constant into any Proc code that references it. 

To define a global constant, choose Editors ► Library ► Constants.

You can use the #define precompiler directive to define compile-time constants. 

Global constants can be addressed using the format <ConstantName>. 

**Related Information**  

[Constants](CONSTANTS.md "Use a constant to refer to a value or message in your Proc code to improve its readability.")

[Compile-Time Constants](compileTimeConstants.md "Compile-time constants represent object names, property values, Proc expressions, and other values in generalized Proc code. When a component is compiled, the Proc compiler replaces each compile-time constant by the actual value defined for that constant.")

#define