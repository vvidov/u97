[📋 Table of Contents](../toc.md)

---

# $nlslocalelist

Return a list of valid locales or the system locale.

Result = $NlsLocaleList{("system")}

## Parameters

  * systemreturn the locale as specified on the operating system

## Return Values

Returns an associative list of available locales, or the system locale

## Use

All components

## Description

You can use the $nlslocalelist to check the system locale or populate a widget's ValRep list, enabling the user to select the locale.

     $valrep (LOCALELIST) = $nlslocalelist

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Language and Locale