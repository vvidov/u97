[📋 Table of Contents](../toc.md)

---

# Time Zones

When handling date and time data, Uniface assumes the date and time are given in the local time zone as defined on the system where processing occurs. You can override this assumption by explicitly defining external and/or internal time zones using Proc and assignment settings.

Proc Function | Assignment Setting | Description  
---|---|---  
$nlstimezone | $NLS_TIME_ZONE | Specify the external time zone to use.  
$nlsinternaltime | $NLS_INTERNAL_TIME | Specify the internal (server) time zone to use.  
  
The Proc functions can also be used to check the current values.

Setting any of these settings and Proc functions influences the date and time values that are:

  * Returned by the Proc functions $clock, $date, and $datim

  * Displayed in fields with data types date, time, or combined date and time

  * Stored and retrieved in the database 

  * Exchanged when using XML, call-in, or call-out

## External Time Zone

If the external time zone is set to a specific time zone, Uniface uses this time zone to interpret and display date and time data. Thus if the local time is 11:13:48 AM on 3 December 2009 in Amsterdam, the value $datim returns is adjusted depending on the how the external time zone is set: 

Time Zone | $datim | Date and Time  
---|---|---  
Europe/Amsterdam | 2009120311134800 | 3 December 2009, 11:13:48 AM  
America/Detroit | 2009120305134800 | 3 December 2009, 5:13:48 AM  
Pacific/Pago-Pago | 2009120223134800 | 3 December 2009, 23:13:48 PM  
  
![Note icon](../images/note_icon.gif)Note:  The way date and time are displayed depend on the locale (as specified by $nlslocale or $NLS_LOCALE) and the display format.

## Internal Time Zone

For applications that store date or time data, it makes sense to use UTC+00:00 as the internal time zone, so that all data conforms to a standard time. For example, if you place an order at 9:00 AM in Detroit, the date is corrected to the UTC time of UTC-05:00. Corrections for Daylight Savings Time are also applied. When retrieving dat from the database, the UTC time is corrected to display the time according to the external time zone.

![Caution icon](../images/caution_icon.jpg)Caution:

Any data that exists in the database prior to setting the internal time is assumed to be stored at GMT+00:00, so it will also be corrected to the external or local time when displayed. 

**Related Information**  

[Display Formats](displayFormats.md "Display formats control how the data is formatted when it is displayed. For example, you may want the date to displayed according to the conventions of the current language and country, or specify the character to be used as the decimal indicator in numbers.")