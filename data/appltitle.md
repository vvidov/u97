[📋 Table of Contents](../toc.md)

---

# $appltitle

Return or set the window title bar text of an application. 

$appltitle

$appltitle = ApplTitle

## Parameters

ApplTitlenew title for the application window; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

## Return Values

Title of the application window. 

## Use

Allowed in application startup shells and in form components (and in service and report components that are not self-contained). 

## Description

The $appltitle function has effect only when the application is using a GUI driver. Changing $appltitle overrides the value defined in the GUI-specific settings.