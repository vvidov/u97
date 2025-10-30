[📋 Table of Contents](../toc.md)

---

# Programming in Uniface

Uniface provides a great deal of built-in behavior for retrieving, storing, and validating data in an application, making it possible to create a working component in a matter of minutes with no programming at all. However, to provide custom behavior and functionality, you need to use Uniface's Proc language. 

Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default or cannot be captured in development object properties. Proc code consists of a series of Proc statements which contain expressions built of fields, variables, and Proc functions. For more information, see [Proc Language](Proc.md "Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties.").

Most Proc is written in triggers associated with entities, fields, components, and menus. Triggers contain the Proc code that is executed when an event occurs. It is also possible to write global Proc and include Proc code in libraries. For more information, see Triggers, [Global Proc](GlobalProcScript.md "Global Proc modules provide common functionality that can be invoked from any application component at runtime."), and [Include Proc](IncludeScript.md "Include Procs are named fragments of Proc that are copied into other Proc during compilation, at the point where they are referenced.").

The structure editor is the Uniface mechanism that understands events, and ensures that all processing occurs correctly. It is therefor useful to know how the structure editor works and how triggers are activated. For more information, see Structure Editor.

Many events are associated with retrieving, modifying, and storing data. Modified data must be validated, which Uniface does by default. Data can be modified by the user in an interactive session, or during processing (usually by Proc). For more information, see [Data Validation](Data_validation1.md "Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.").

**Subtopics**

  * [Proc Language](Proc.md)  
Proc is Uniface's procedural programming language. It is used to define application behavior that is not available by default, or that cannot be captured in development object properties. 
  * Searching Proc  
You can search for commands, operations, operands and other expressions in all Proc code, or in selected locations based on type of Proc module and type of development object. 
  * [Data Handling in Proc](Handling_data_in_Proc.md)  
The Proc language enables you to convert data from one type to another, perform arithmetic operations, extract data values, and perform string substitution. Uniface carries out implicit type conversion whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. The Proc language also provides a number of functions that allow you to convert from one data type to another.
  * [List Handling in Proc](listHandling.md)  
Uniface provides Proc instructions that enable you to build lists, retrieve items from lists, and sort lists based on various criteria.
  * Sorting Data in Proc  
Uniface provides Proc instructions for sorting entity occurrences in hitlists and lists created in Proc. It is possible to perform multi-level sorting, enabling you to sort by several fields, each with its own sort criteria.
  * [Transforming Complex Data Using Structs](HandlingComplexDynamicData.md)  
You can dynamically transform complex data structures, such as XML, JSON, or Uniface component structures, into another format using in-memory data structures called Structs. 
  * [Managing Files in Proc](Local_file_management_intro.md)  
Uniface Proc instructions enable you to read, write, copy, move, rename, and delete files and directories, either locally or by going through file redirections in your assignment file. Uniface can also read or write directly to zip archives.
  * [Default Proc for Triggers](defaultProcForTriggers.md)  
Uniface default definitions are used when you create or generate a new startup shell, component, entity, or field. The defaults are stored in the Repository as regular definitions with reserved names.
  * Triggers  
Triggers are containers for Proc code that are executed when an event occurs (such as a user action, Proc statement, asynchronous interrupt, or GUI event). 
  * [Data Validation](Data_validation1.md)  
Uniface validates modified data to ensure that it is correct, meaning that it conforms to the declarative and procedural rules defined by the developer. Declarative validation is based on model-level definitions for your fields and entities. Procedural validation is provided by the Validate triggers. Validation can be initiated explicitly or implicitly.
  * [Printing from Uniface](printing_1.md)  
Uniface supports printing from presentation components, which determine the content and layout of the data to be printed. 

**Related reference information:**  

[Proc: Statements](Proc_statements_IS.md "The Uniface Proc language consists of a series of Proc statements that cause Uniface to perform specified actions, such as running a form, retrieving data, locking an occurrence, calling another Proc module, and so on.")

[Proc: Functions](Proc_functions_IS.md)

[Proc: Data Types](DataTypes.md "Data types define the characteristics of the data and determine how Uniface handles the data during processing and storage. They are specified for parameters, variables, and return values in Proc, as well as for fields, global variables, and component variables.")

[Proc: Precompiler Directives and Compile-Time Constants](Precompiler_processing_IS.md "Precompiler directives and compile-time constants enable you to produce generalized, reusable Proc code. They allow you to determine the exact composition of the Proc code that will be compiled.")

[Proc: Predefined Operations](PredefinedOperations.md "Predefined operations consist of selected component triggers, which are treated as the component's default operations, and reserved operation names that can be explicitly implemented in the Operations trigger of a component.")

Proc: Struct Functions

Triggers: Standard

[Triggers: Extended](Extended_triggers_IS.md "Extended triggers are script modules that are executed in response to events associated with a widget. They can be fired as a result of user actions, such as clicking a widget, or they can be invoked by the callfieldtrigger Proc command.")