[📋 Table of Contents](../toc.md)

---

# $applname

Return the name of the startup shell. 

$applname

## Return Values

  * String that contains the name of the current startup shell (in uppercase). 

  * Name of its application server, if component is remote (that is, a service, session service, entity service or report running on a server) . 

## Use

Allowed in form components (and in service, session service, entity service and report components that are not self-contained). 

## Description

The name is returned with uppercase letters, so this name is not necessarily the same as the application name seen by the operating system. For example, applications built on a Unix platform are created in lowercase, but $applname returns the Uniface application name, which is in uppercase. 

One use for $applname could be to restrict the use of a global Proc to certain (named) applications; a test on the value of $applname at the start of the Proc module could prevent use of the module by returning immediately. If you distribute only the object code for your global Proc (in UAR files containing \prc\\*.prc , for example) and not the source, you can use this technique to prevent unauthorized use of the global Proc. 

The following example outputs an initial message and a final message when the startup shell BOOK is run: 

    ; trigger: Application Execute
    putmess "Started application %%$applname at %%$clock"
    run "MAIN_MENU"
    putmess "Terminated application %%$applname at %%$clock"

**Related Information**  

$entname

$fieldname

$instancename