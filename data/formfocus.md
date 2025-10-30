[📋 Table of Contents](../toc.md)

---

# $formfocus

Return the name of the form instance that has focus. 

$formfocus

## Return Values

String that contains the name of the form instance (or form in a sequence of modal forms) that currently has focus. 

## Use

Allowed in form components, and in service and report components that are not self-contained.

## Description

The $formfocus function is particularly useful in (local) services and global Procs. 

## Example: Reporting the Instance that has Focus 

The following example reports the name of the instance that currently has focus in the message frame: 

    putmess "The form instance %%$formfocus has focus."

**Related Information**  

setformfocus

Form Gets Focus

Form Loses Focus