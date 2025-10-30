[📋 Table of Contents](../toc.md)

---

# #include

Copy the specified include Proc. 

#include {Library:}Module

## Parameters

  * Libraryname of the library containing Module. If omitted, the library of the current component, global Proc, menu, and so on, is used, as appropriate. 

  * Modulename of an include Proc

## Description

The #include directive copies the contents of the specified include Proc into the Proc code being generated. 

The component MYCOMP contains a component variable, $TRIG_TRACE$, that can be set dynamically at run time to turn trigger tracing on and off. Whenever this variable is TRUE, a message is added to the message frame at the start of each trigger. 

Each trigger in MYCOMP begins with an #include directive referencing the include Proc START_TRIG in library MYLIB; for example: 

     #include MYLIB:START_TRIG

The include Proc START_TRIG in library MYLIB contains the following: 

     ;Trigger: <$triggerAbbr>
    if ($TRIG_TRACE$)
       putmess "Entering trigger <$triggerAbbr>"
    endif

For a field-level Detail trigger, the precompiler hands the following Proc code to the compiler: 

     ;Trigger: DTLF
    if ($TRIG_TRACE$)
       putmess "Entering trigger DTLF"
    endif

**Related Information**  

[Include Proc](IncludeScript.md "Include Procs are named fragments of Proc that are copied into other Proc during compilation, at the point where they are referenced.")