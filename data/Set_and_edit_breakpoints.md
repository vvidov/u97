[📋 Table of Contents](../toc.md)

---

# Working with Breakpoints

You can set breakpoints on Proc instructions, triggers, errors, or conditions.

  * To set or remove a single breakpoint for a Proc instruction, you can: 

    1. Select it in the Module pane of the Debugger and click the Toggle breakpoint icon  ![Toggle breakpoint icon](../images/toggle1.gif) (or choose Debug ► Toggle Breakpoint).

    2. Select it int the Browser window and click the Toggle breakpoint icon.  ![Toggle breakpoint icon](../images/toggle1.gif)

  * To add, edit, or remove multiple breakpoints multiple breakpoints at specific locations in Proc modules: 

    1. Choose Debug ► Edit Breakpoints and click Add. 

A line is added to the Location list with initial values for Structure and Module names, and for the Details fields.

    2. Enter the values for the Details fields, then click OK. 

       * Structure

       * Type

       * Module

       * Line

    3. Optionally enter a conditional expression in the Condition field.

    4. To remove breakpoints, select the breakpoint in the Location list and click Remove.

  * To set a breakpoint on specific triggers, choose View ► Settings and click Triggers. 

  * To set a breakpoint on the occurrence of specific Proc errors use the Errors tab of the Settings form. 

  * To clear breakpoints (except breaks on triggers and Proc errors), choose Debug ► Clear All Breakpoints.

**Related Information**  

[Breakpoints](Breakpoints.md "A breakpoint is a marked code line, trigger, error, or condition that forces the application or component to break and the Debugger to take control of execution.")