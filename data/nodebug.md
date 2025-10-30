[📋 Table of Contents](../toc.md)

---

# nodebug

Stop the character mode debugger, or, in the case of the interactive Debugger, return focus to the application. 

nodebug

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The nodebug statement turns off the character mode debugger. If you only want to activate the debugger for a specific trigger, start the trigger with a debug statement and terminate the trigger with nodebug. 

The nop debugger instruction has no effect on the nodebug statement. The dump and xtrace Proc debugger instructions stop their processing when they encounter a nodebug statement. 

In the case of the interactive Debugger, the nodebug statement returns focus to the application. 

## Example: Enabling and Disabling Debugging 

The following example enables debugging and starts an editing session, then, when the edit session is completed, exits debug mode: 

    ; trigger: Execute
    ; enter debug mode
    ; start editing session
    ; cancel debug mode when form is exited
    
    debug
    edit
    nodebug

**Related Information**  

[Debugging in Character Mode](DebuggingInCharacterMode.md "On a client running in character mode, the debug Proc statement causes a debug command line to be displayed at the bottom of the screen.")

[dump](debug_dump.md "Dump Proc instructions to the screen or message frame.")

[nop](debug_nop.md "Skip the current statement without executing it")

[xtrace](debug_xtrace.md "Start or stop the extended trace facility")

[debug](debug.md "Start the interactive Debugger.")