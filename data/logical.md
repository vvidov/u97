[📋 Table of Contents](../toc.md)

---

# $logical

Return a logical value defined in the assignment file. 

$logical( LogicalName)

## Parameters

LogicalNamename of a logical symbol defined in the [LOGICALS] section of the assignment file; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

## Return Values

  * Value associated with the logical symbol name.

  * empty string (""), if LogicalName is not found.

## Use

Allowed in all Uniface component types.

## Example: Setting Directory Locations in Proc

You can use logicals to allow you to spawn platform-specific commands. Consider the following section in an assignment file: 

    [LOGICALS]
    work_directory = c:\my_app\test\work

This logical symbol can be used in Proc to refer to the appropriate directory: 

    WorkDir = $logical("work_directory")
    SubDir = "%%$logical("work_directory")%%%\axel"

The results of these statements are:

  * WorkDir contains c:\my_app\test\work

  * SubDir contains c:\my_app\test\work\axel

## Example: Enabling the Debugger in a Deployed Application

To enable the debugger to be started in a deployed application:

  1. Add the following Proc code to the Switch Keyboard trigger of the startup shell:
         
         ; Switch keyboard trigger
         if ($logical("SwitchKeyboard") = "debug")
             debug
         endif

  2. If debugging is required for some reason in the deployed application, add SwitchKeyboard=debug to the [LOGICALS] section of the assignment file, and activate the trigger by pressing GOLD Y.

**Related Information**  

[[LOGICALS]](_LOGICALS__15A4D2B42206DC1B1A5EFA06E98F7D72.html "Definitions in the \[LOGICALS\] section contain two-part assignments that you can use to establish logical values that can be accessed using the $logical Proc function.")