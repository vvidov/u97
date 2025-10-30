[📋 Table of Contents](../toc.md)

---

# /frm

Compile Uniface form components. 

{/frm} {/inf | /war} {/lis{=2}} 

        {/aft=DateTime} {/bef=DateTime} {/nodebug} {Form} 

## Switches

  * /inf

  * /war

  * /lis

  * /aft= or /bef=

  * /nodebug

## Parameters

Formname of the form to compile; if omitted, all forms are compiled (after considering any subswitches). You can use wildcard characters to specify a group of forms. 

## Use With

idf.exeUniface Development Environment

## Description

The location of compiled forms (files with an .frm extension) is determined by the $RSO path.

By default, /frm displays only error messages. (Compiling interactively displays both error and warning messages by default.) Use the /inf, /war, and /lis subswitches to increase the amount of information displayed. 

Use the /nodebug subswitch to specify that the compiled component(s) cannot be debugged.

The following example compiles all forms: 

    /frm *

The following example compiles all forms with names ending with LIST: 

    /frm *list

The following example compiles the form RFQDATA and creates a Proc module listing: 

    /frm /lis rfqdata

The following example compiles all forms _except_ RFQDATA, displaying the warning messages. Try double quotation marks (") if your system does not allow the wildcard character exclamation mark (!). 

    /frm /war "!rfqdata"

**Related Information**  

[Forms](formComponents.md "Form components provide the user interface for Windows applications. They are always executed on the local client system and can be modal \(form retains focus until it is closed\) or non-modal \(users can switch focus to other forms\). They can also be used for character-based applications.")