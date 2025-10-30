[📋 Table of Contents](../toc.md)

---

# $nlstimezonelist

Returns a list of time zones.

Result  = $nlstimezonelist{("system")}

## Parameters

systemreturn the system time zone

## Return Values

Returns an associative list of value-representation pairs for valid time zones.

## Use

All components

## Description

You can use the $nlstimezonelist to populate a widget's ValRep list, enabling the user to select the local time zone.

     $valrep (TIMEZONES) = $nlstimezonelist

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Time Zones