[📋 Table of Contents](../toc.md)

---

#  Watches

Watches are designated fields, variables, expressions, and functions that are continuously monitored while the application or component is debugged.

You can set a watch for: 

  * Fieldsall fields, whether defined in the application model or only in a component. Specify fully qualified fields (field and entity) to avoid confusion with local variables that may have the same name.

  * Variablesall variables, including local, component, global, and general purpose variables ($1 through $99). 

  * Expressionsany expression that the Uniface expression evaluator understands. If an expression is out of scope, for example, when a variable or field used in the expression is not in the current trigger, operation, local Proc module, or so on, unexpected values can occur, or the expression can appear as undefined (a Proc error). 

  * Functionsall Uniface functions. 

![Note icon](../images/note_icon.gif)Note:  The Debugger does not allow you to change the value of a Proc function. 

$status and $procerror are automatically included in the Watches window because of their importance in debugging an application. These functions provide information on the results of the previously executed Proc statement. 

![Caution icon](../images/caution_icon.jpg)Caution:

It is recommended that you avoid setting a Proc entry as a watch. If a Proc entry is set as a watch, it is executed for every step as you step through code in the Debugger. This can implicitly change the values of $status with each step, which can affect the Proc that is subsequently executed. Other variables may also be set, including $result, $procerror, $procerrorcontext, and $procreturncontext. 

Named constants, such as component and global constants, cannot be watched. At compile time, Uniface replaces all constant names with the actual expression value of that constant. Uniface debugging is done at deployment time (on compiled components), so the constant names are no longer available. 

Watches constitute part of the Debugger state.

**Subtopics**

  * Working with Watches  

  * [Changing the Value of a Field, Variable, or Watch](Change_the_value_of_a_field_variable_or_watch.md)  

**Related Information**  

Working with Watches

[Changing the Value of a Field, Variable, or Watch](Change_the_value_of_a_field_variable_or_watch.md)

[Debugger State](Debugger_state.md "The state of the Debugger consists of current settings, watches, and breakpoints. The current state can be saved as a named configuration for repeated use.")

Variables