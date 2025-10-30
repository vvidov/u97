[📋 Table of Contents](../toc.md)

---

# Define Global Constant

Define a constant that is available throughout the application. Use a constant to refer to a value or message to improve the readability of your Proc code. During compilation, constants are substituted into the Proc code.

You define a global constant in a library. It is then available to all who have access to that library. Reference a global constant using the constant name from any trigger. 

![Note icon](../images/note_icon.gif)Note:  A new or updated global constant is automatically compiled when you save it. 

## Fields

  * Constant [Name](Name_ULABEL.md "Name of the development object, which uniqely identifies the object in Uniface")

  * Expressionenter string of up to 255 characters. This can be a value or a message. This text replaces references to the constant when the component is compiled.

  * [Description](Description_UDESCR.md "Brief description of the development object.")

**Related Information**  

[Constants](CONSTANTS.md "Use a constant to refer to a value or message in your Proc code to improve its readability.")

[Compile-Time Constants](compileTimeConstants.md "Compile-time constants represent object names, property values, Proc expressions, and other values in generalized Proc code. When a component is compiled, the Proc compiler replaces each compile-time constant by the actual value defined for that constant.")