[📋 Table of Contents](../toc.md)

---

# Proc Language

Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties. 

The Proc language is composed of statements, functions, expressions, and operators, which are used to manipulate data in fields, entities, and variables. 

You can use Proc to: 

  * Manipulate components, entities, occurrences, and fields

  * Perform data calculations and list processing

  * Manipulate data in tree-like structures

  * Handle DBMS I/O

  * Manage process flow

  * Communicate between components 

  * Provide error handling

  * Manage and manipulate files

Table 1. Features of Proc Language Feature |  Description |  More Information  
---|---|---  
String substitution |  Substitute the exact value of a field or variable at the requested point in a string.  |  Substitution in String Values  
Field indirection |  Reference the contents of a field using an operand that contains the field name.  |  [Fields](Fields.md "You can use fields as operands in expressions. The Proc interpreter understands that the field name refers to the contents of the field, not the field name itself.")  
Data type conversion  |  The data type of a field is implicitly converted if assigned to a non-matching type. Proc functions are also available for explicit type conversions.  |  [Implicit Type Conversion](Implicit_type_conversion.md "Uniface implicitly converts the data type whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types.") [Explicit Type Conversion](Explicit_type_conversion.md "The Proc language provides a number of functions that allow you to convert from one data type to another.")  
Conditional processing |  Processing is dependent on conditions expressed in if-then-else, do-while, and for-case constructions. |  [for](for.md "Define a counter-based processing loop.") [forentity](forentity.md "Defines a loop that processes all the occurrences of an entity.") [forlist](forlist.md "Defines a loop that processes all items in an indexed list.") [forlist /id](forlist_id.md "Defines a loop that processes all items in an associative list of paired items.") [if](if.md "Define an if/endif conditional block.") repeat selectcase while  
Operators |  Arithmetic, relational, logical, and access  |  [Operators](Operators.md "Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.")  
Date and time arithmetic |  Add, subtract, and calculate dates and times using a variety of units and functions.  |  [Arithmetic With Date and Time Values](Arithmetic_with_date_and_time_values.md "To perform arithmetic with date and time values, Uniface converts these values internally to the equivalent number of days.")  
Data extraction |  Extract specific parts of Number, String, Date, or Time values.  |  [Extracting Values From Numeric Data](Numeric_data.md "When you are working with data stored as a Numeric or Float value, you can extract information such as the integer part or the fractional part of a value. This extraction is done with a numeric extraction parameter.") [Extracting Values From Date and Time Data](Extracting_values_from_date_and_time_data.md "When you are working with data stored as a Date, a Time, or a Datetime, you can extract information such as the week number from a date, the month name from a date, or the number of minutes in a particular time. The type of data to be extracted is specified by the parameter.") [Extracting Values From String Data](Extracting_values_from_string_data.md "When you are working with data stored as a string, you can extract substrings from the total string. This extraction is done by specifying the offset within the string, indicating from which position you want to extract the substring.")  
List manipulation |  Create, assign, delete, sort, and display lists.  |  [Lists and Sublists](Lists_of_items.md "A list is a group of related items homogeneous items collected into a single unit, the list. Every item in a list is assumed to have the same structure.")  
Complex data manipulation |  Create, move, copy, and delete data in tree-like structures |  Structs [Transforming Complex Data Using Structs](HandlingComplexDynamicData.md "You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs.")  
SQL hooks |  Pass DML strings to the DBMS, unparsed by Uniface (as long as this is supported by the DBMS connector) |  sql  
3GL calling |  Execute non-Uniface programs or routines. |  [activate](activate.md "Starts an operation on a specified component.")  
  
**Subtopics**

  * [Proc Modules](ProcModules.md)  
Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules. 
  * Statements  
A statement causes Uniface to execute the specified action. Statements can be used to, for example, activate a component, perform database I/O, or call another Proc module.
  * [Functions](Functions_1.md)  
The Proc programming language provides many functions to access or manipulate data or return information about the status of the structure editor.
  * [Operators](Operators.md)  
Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.
  * [Assignments](Assignments_1.md)  
In Proc, the equal sign (=) assigns the result of an expression to a local variable, component variable, global variable, field, or status function.
  * [Expressions](expressions.md)  
An expression is a Proc statement that, after execution, resolves to a value. An expression cannot be executed by itself; it is always used as part of an assignment, condition, or argument, or in a string substitution.
  * [Conditions](conditions.md)  
A condition is a logical expression that evaluates to a boolean value. It is typically used in conditional processing initiated by Proc statements such as if, repeat, selectcase, and while.
  * Return Values and Proc Errors  
Return values from Proc modules can be accessed via the $status function. This function always contains any value given as an argument to the return or exit statement. 
  * [Comments](Comments.md)  
Uniface recognizes the first semicolon (;) on a line that occurs outside a string constant, as the start of a comment. All the remaining characters, with the exception of a continuation marker (%\), on the line are treated as comment. 
  * [Line Continuation](LineContinuation.md)  
To make long lines of Proc code easier to read and maintain, you can use the line continuation marker (%\). Place the marker at the end of a line, directly followed by a carriage return (or spaces, tabs, a comment and a carriage return).
  * [Proc Labels](Labels.md)  
A label allows you to name a line of Proc code. This line can then be branched to with a goto statement. 
  * Uniface Data Types  
Data types are classifications for data containers, such as fields, variables, parameters, and return values. They define the characteristics of the data and determine how the data is handled during processing and storage. Uniface has scalar data types and reference data types. 
  * [Handles](Handles2.md)  
A handle is a reference to an object, such as a synchronous component instance, entity, occurrence, or field. Handles can be used to call operations on the referenced object, or to pass these objects as variables and parameters.
  * Structs  
A Struct is a tree-like data structure in memory that is used to dynamically manipulate complex data and transform it from or to XML or Uniface component data. Variables of type struct are used to access the Struct. Proc commands, access operators, and information functions enable you create, build, and manipulate the Struct. 
  * [Null Values](NULLValues.md)  
A Null value means that the value of a field, variable or parameter is undefined. Variables and parameters are implicitly initialized to Null when they are declared. For String or Struct data types, Uniface provides some special handling. 
  * [Precompiler Directives and Compile-Time Constants](Precompiler_directives_IS.md)  
Precompiler processing for the Uniface compiler helps to produce generalized, reusable Proc code. Precompiler directives and compile-time constants allow you to determine the exact composition of the Proc code that will be compiled.