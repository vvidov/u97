[📋 Table of Contents](../toc.md)

---

# $formtitle

Return or set the window title bar of a form. 

$formtitle

$formtitle = FormTitle

## Parameters

FormTitlenew title for the form; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. The maximum number of characters that can be assigned is 127.

## Return Values

Title of the current form or form instance.

Initially, $formtitle returns the title of the form as defined in the form properties, or the instance name, if no title has been set. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $formtitle function has effect only when an application is using a GUI driver. Changing $formtitle overrides the value defined in the GUI-specific settings. 

You can use $formtitle to set the window title bar of a form by specifying FormTitle. 

## Example: Naming Forms 

The following example uses $formtitle to name the form window after the race season the user is accessing: 

    ; FORMULA 1 Application
    ; form: W_RACE
    ; trigger: Execute
    
    $valrep(RACE_DLIST.RACE) = $$list
    $formtitle = "Races window - %%$$season season"
    call lp_clearvars
    edit