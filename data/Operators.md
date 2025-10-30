[📋 Table of Contents](../toc.md)

---

# Operators

Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.

The following operators can be used in Proc expressions.

Table 1. Proc Operators Type  |  Operator  |  Description  |  Precedence  
---|---|---|---  
Indirection |  @ |  Field Indirection |  1  
Dereference |  ->Identifier { } |  Struct Dereference and Operation Activation Struct Index |  2  
Extraction  |  [ ] |  Extraction |  3  
Indirect dereference  |  ->"SubstitutionString" |  Dereference with string substiution |  4  
[Arithmetic Operators](Arithmetic_operators.md "Arithmetic operators take numerical values as operands and return a single numerical value.") |  *  / % |  Multiplication  Division  Modulus  |  5  
+ - |  Addition  Subtraction  |  6  
Relational Operators |  < <= != = == >= > |  Less than  Less than or equal to  Not equal to  Equal to  Equal to  Greater than or equal to  Greater than  |  7  
[Logical Operators](Logical_operators.md "Logical operators take two conditions as operands, and return a Boolean value that expresses whether one, both, or none of the conditions is true.") |  ! |  Logical NOT  |  8  
& |  Logical AND  |  9   
| |  Logical OR  |  10  
  
![Note icon](../images/note_icon.gif)Note:  Do not confuse operators with profile characters that can appear as data in fields. Profile characters can be placed in fields during query-by-form operations, either by Proc statements or by entering directly. 

## Precedence

Operators are evaluated in order of precedence, with precedence 1 being the highest. The operator precedence defines which operator takes precedence when Uniface evaluates expressions with several operators. In an expression: 

  * All operators with a higher precedence are evaluated before those of a lower precedence. 

  * Operators with the same precedence are evaluated from left to right. 

  * An expression in (parentheses) is evaluated before the outer part. 

For example, the expression: 

     3 * 6 - 4 / 2

evaluates to 16, while the following expression evaluates to 3: 

     3 * ( 6 - 4 ) / 2

## Compound Operators

Compound operators combine the assignment operator (=) with an arithmetic operator. They provide a shorthand notation when performing an arithmetic calculation on the value of a field or variable and assigning the result to the same field or variable. For example:

  * A += 1 is equal to A = A + 1

  * A -= 1 is equal to A = A - 1

  * A *= 2 is equal to A = A * 2 

  * A /= 3 is equal to A = A / 3

  * A %= 10 is equal to A = A % 10

**Subtopics**

  * [Access Operators](DereferenceOperators.md)  
Access operators refer to members of a Struct or operations of an object. They enable to you to query and assign values to Struct members and activate operations using object handles.
  * [Arithmetic Operators](Arithmetic_operators.md)  
Arithmetic operators take numerical values as operands and return a single numerical value. 
  * Relational Operators  
Relational operators take two operands, compare their values, and return a Boolean value (true or false). They are typically used in conditional expressions to test whether a condition is true, or not.
  * [Logical Operators](Logical_operators.md)  
Logical operators take two conditions as operands, and return a Boolean value that expresses whether one, both, or none of the conditions is true.

**Related Information**  

[Expressions](expressions.md "An expression is a Proc statement that, after execution, resolves to a value. An expression cannot be executed by itself; it is always used as part of an assignment, condition, or argument, or in a string substitution.")

[Access Operators](DereferenceOperators.md "Access operators refer to members of a Struct or operations of an object. They enable to you to query and assign values to Struct members and activate operations using object handles.")

[Extracting Values From String Data](Extracting_values_from_string_data.md "When you are working with data stored as a string, you can extract substrings from the total string. This extraction is done by specifying the offset within the string, indicating from which position you want to extract the substring.")

Substitution in String Values

[Fields](Fields.md "You can use fields as operands in expressions. The Proc interpreter understands that the field name refers to the contents of the field, not the field name itself.")