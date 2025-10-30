[📋 Table of Contents](../toc.md)

---

# Proc Modules in Triggers

Each component contains many triggers and each trigger can contain one or more Proc modules. A Proc module starts with an entry or operation statement, or at the beginning of the Proc code in a trigger. A Proc module is terminated by an end statement, another entry or operation statement, or the end of the Proc code in a trigger. 

When you leave a trigger, all the modules in a trigger are checked for syntactic correctness. No object code is produced at this time. 

The following limitations apply:

  * Maximum size of the compiled Proc code for an individual module is 32 kilobytes, except those in an Option trigger.

  * In the Option trigger of a menu item, the maximum total size for all modules is 32 kilobytes. If this size limitation presents a problem, break the offending modules into smaller modules. 

  * A maximum of 127 labels can be used per module. Labels are used with the blockdata, call, entry, and goto statements. 

The compiler generates labels for modules that do not start with an entry statement. For more finromation, see [Component Compilation](Component_compilation.md "The Proc compiler uses the compiled trigger object code to build a cross-reference table that is used to resolve references to labels. Labels in one trigger can be referenced by another, as can global Procs.")

  * Apart from a limit of 127 labels per module, no Proc statement may exceed 1023 bytes or 63 lines in total. (For more information, see Statements.) 

In the following example Proc code, the labels appear in uppercase: 

    entry SUB1
       call SUB2
       if ($status < 0) goto ERROR
       LOOP:
         call SUB2
         if ($status < 0) goto ERROR
         string = $MSGTXT
         message (string)
         call SUB3
         if ($status < 0) goto OK
         goto LOOP
       ERROR: return -1
       OK: return 0
       MSGTXT:blockdata +
         hello there
         +
    end

For the above code, the compiler generates the 13 labels. These labels are: 

  * SUB1

  * SUB2 (twice) 

  * SUB3

  * ERROR (three times) 

  * LOOP (twice) 

  * OK (twice) 

  * MSGTXT (twice) 

**Related Information**  

[Proc Modules](ProcModules.md "Proc modules are named collections of Proc that can be called in some way. The type of module determines how it can be called. Each component contains many triggers and each trigger can contain one or more Proc modules.")