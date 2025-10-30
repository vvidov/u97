[📋 Table of Contents](../toc.md)

---

# $nlstimezone

Return the current external time zone setting, or set it to a new value.

$nlstimezone =TimeZone | "classic" | "system"

Result = $nlstimezone

## Arguments

  * TimeZonename of the time zone as defined in the International Components for Unicode (ICU). For example, America/Detroit or EST.

![Tip icon](../images/tip_icon.jpg)Tip: You can use the $nlstimezonelist function to get the list of valid time zones, or the time zones available on the system.

  * classicno time zone is specified. All date and time data is treated as being at the local time as specified on the executing system, and no time zone-based corrections are applied. Default.

  * systemuse the time zone as set on the local system; Windows only.

## Return Values

Returns the current setting.

## Use

Allowed in all Uniface component types.

## Description

When setting $nlstimezone, you can specify a string, field, or variable that evaluates to a string. Setting $nlstimezone overrides the value set by $NLS_TIME_ZONE in the assignment file (if defined). 

Setting the value of $nlstimezone and/or $nlsinternaltime influences the date and time of values that are:

  * Returned by the Proc functions $clock, $date, and $datim

  * Displayed in fields with data types date, time, or combined date and time

  * Stored and retrieved in the database 

  * Exchanged when using XML, call-in, or call-out

If $nlstimezone is set to classic, no time zone-related processing occurrs. It is assumed that all times are the local time. This is Uniface default behavior.

![Note icon](../images/note_icon.gif)Note: Prior to Uniface 9.4, setting the Windows environment variable TZ had no effect on the operating system date and time returned by Uniface. Since the availablity of $NLS_TIME_ZONE, this setting is taken into consideration, even if $NLS_TIME_ZONE is set to classic. To ensure that the date and time data used by Uniface is in sync with Windows, set $NLS_TIME_ZONE to System.

If $nlstimezone is set to a specific time zone or to system, time zone corrections can be applied, such as daylight savings time are applied. 

## Example: $nlstimezone

     ;Value Changed trigger of TIMEZONELIST
    $nlstimezone = TIMEZONELIST
    CURRENTDATETIME = $datim

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Time Zones

$NLS_TIME_ZONE

[$clock](clock.md "Return the system time or convert the argument to the Time data type.")

[$date](date.md "Return the current date or convert the argument to the Date data type.")

[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.")

[$nlsinternaltime](nlsinternaltime.md "Specify whether to use Coordinated Universal Time \(UTC+00:00\) as the internal time zone.")

[$nlstimezonelist](nlstimezonelist.md "Returns a list of time zones.")