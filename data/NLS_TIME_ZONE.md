[📋 Table of Contents](../toc.md)

---

# $NLS_TIME_ZONE

Specify the external time zone to use for returning, formatting, parsing, storing, retrieving, or exchanging date and time data.

$NLS_TIME_ZONE { = } TimeZone | classic | system

## Arguments

  * TimeZonename of the time zone as defined in the International Components for Unicode. For example, America/Detroit or EST.

  * classicno time zone is specified. All date and time data is treated as being at the local time as specified on the executing system, and no time zone-based corrections are applied.

  * systemuse the time zone as set on the local system; Windows only.

## Defaults

Assignment file: |  Application assignment file  
---|---  
Section: |  [SETTINGS]  
Default value: |  classic, if omitted or not specified  
  
## Description

Setting the $nlstimezone Proc function overrides the value set by $NLS_TIME_ZONE in the assignment file (if defined). 

Setting the value of $NLS_TIME_ZONE and/or $NLS_INTERNAL_TIME influences the date and time of values that are:

  * Returned by the Proc functions $clock, $date, and $datim

  * Displayed in fields with data types date, time, or combined date and time

  * Stored and retrieved in the database 

  * Exchanged when using XML, call-in, or call-out

If $nlstimezone is set to a specific time zone or to system, time zone corrections can be applied, such as daylight savings time are applied. 

If $nlstimezone is set to classic, no time zone-related processing occurs  (unless the TZ environment variable is set on Windows). It is assumed that all times are the local time. This is Uniface default behavior.

![Note icon](../images/note_icon.gif)Note: Prior to Uniface 9.4, setting the Windows environment variable TZ had no effect on the operating system date and time returned by Uniface. Since the availability of $NLS_TIME_ZONE, this setting is taken into consideration, even if $NLS_TIME_ZONE is set to classic. To ensure that the date and time data used by Uniface is in sync with Windows, set $NLS_TIME_ZONE to System.

**Related Information**  

Time Zones

[$NLS_INTERNAL_TIME](NLS_INTERNAL_TIME.md "Specify whether to use Coordinated Universal Time \(UTC+00:00\) as the internal time zone.")

[$clock](clock.md "Return the system time or convert the argument to the Time data type.")

[$date](date.md "Return the current date or convert the argument to the Date data type.")

[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.")

[$nlstimezone](nlstimezone.md "Return the current external time zone setting, or set it to a new value.")

[$nlstimezonelist](nlstimezonelist.md "Returns a list of time zones.")

[$nlsinternaltime](nlsinternaltime.md "Specify whether to use Coordinated Universal Time \(UTC+00:00\) as the internal time zone.")