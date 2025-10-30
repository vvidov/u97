[📋 Table of Contents](../toc.md)

---

# Settings: Tracing

Choose the level or type of Proc-related tracing to be displayed in the message frame or transcript window. 

The location where messages are displayed is determined by the settings in the Message Frame tab.

Proc error numbers -59, -65, -1109, -1121, -1122, and -1123 are always logged regardless of the tracing options that are set. 

## Fields

  * Trace Print Levelthe type of Proc-related information to be displayed 

    * Validationsteps in the Uniface validation processes. 

    * Triggers triggers that are activated and exited. Triggers are identified by their abbreviation and the name of their associated component, entity, or field. ACT indicates that the trigger is activate, END that it is exited. 

    * Transient Proc errors$procerror and $procerrorcontext information for Proc errors that do not change the value of $status; for example, when an expression contains a function that fails. 

    * Proc errors$procerror and $procerrorcontext information for each Proc error in which the execution of the Proc statement fails. These types of Proc errors set $status to a negative number.

    * Activate errors$procerror and $procerrorcontext information for the activate-related Proc errors: -50, -51, and -58.

  * Proc tracingall Proc statements that are executed

You can more easily view the context of Proc errors by choosing View ► Error Context.

**Related Information**  

[Settings: I/O Print](UDBGSE31.md "Choose the level of I/O messages that are displayed in the message frame or transcript window.")

Settings: Triggers

Settings: Errors

Settings: Message Frame

Error Context

[Return Values and Proc Errors](Return_values.md "Return values from Proc modules can be accessed via the $status function. This function always contains any value given as an argument to the return or exit statement.")

[Trigger Name Abbreviations](Trigger_name_abbreviations_IS.md "Each trigger has a shortened name that is used when space requires. These appear in compiled Proc listings and the Uniface Debugger. The abbreviated name for a trigger is used for presenting the location of the next statement.")