[📋 Table of Contents](../toc.md)

---

# Constants

Use a constant to refer to a value or message in your Proc code to improve its readability. 

In particular, to:

  * Maintain consistency within your Proc modules

  * Reduce your need to remember numbers by replacing them with meaningful logical names

Before you make your definitions, decide if the constant you want to use is needed globally. It is not useful to define a global constant for something that will be used in only one component.

Component constants are defined at component level and belong only to the component in which they have been defined. They cannot be used by any other component. Note that:

  * You can reference a component constant from any trigger in the component.

  * A new or updated constant is automatically compiled when you save it.

**Subtopics**

  * Global Constants  
Global constants are named expressions defined in a library. During compilation, Uniface inserts the value of the constant into any Proc code that references it. 
  * Numeric Constants  
A number can be given as an integer or a decimal, for example, 123 or 1.23 are both acceptable. If you want to use scientific (or exponential) notation for a number in an expression, you must enclose the number in double quotation marks ("). 
  * String Constants  
A string constant is enclosed in double quotation marks ("). Any ASCII character is a valid character in a constant string. A block of text defined with the blockdata instruction can also be a string constant.
  * Date and Time Constants  
To create date and time constants, each unit of date and time has its own code which can only be used in combination with numeric integer constants. 

**Related Information**  

Global Constants

Date and Time Constants

[Numeric Constants](Numeric_constants_2383ED3D8890AB80BC736C74B2BD62A8.html "A number can be given as an integer or a decimal, for example, 123 or 1.23 are both acceptable. If you want to use scientific \(or exponential\) notation for a number in an expression, you must enclose the number in double quotation marks \("\).")

[String Constants](String_constants_5C8EF90ED557CACD95016D037EA7F484.html "A string constant is enclosed in double quotation marks \("\). Any ASCII character is a valid character in a constant string. A block of text defined with the blockdata instruction can also be a string constant.")

Syntax Strings for Pattern Matching