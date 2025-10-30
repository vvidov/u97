[📋 Table of Contents](../toc.md)

---

# Date and Time Data Types

## Date and Time Data Types

If a Date or Time field uses an E packing code, Uniface automatically adds a NULL date or time to the date to be stored. 

## Datetime Data Type

For field Datetime data type, Uniface provides defaults in the case of partially filled fields: 

  * If both the date and time have been omitted, the value is assumed to be NULL. 

  * If the date has been omitted while a time is specified, the day, month and year default to the current day, the current month and the current year, respectively. 

  * If an incomplete date is specified, a missing day defaults to 1, a missing month defaults to the current month, and a missing year defaults to the current year. 

## Linear Date and Time Data Types

The range of values that a Linear Date field can have is from 0 (days) through 10,000 years (that is, 3,652,425 days). Only a whole number of days is allowed; that is, you cannot specify hours, minutes and so on. 

The range of values that Linear Time may have is 0 to 24 hours. If more specific time information is required, use the Linear Datetime or Linear Date data type format. 

The range of values that a Linear Datetime field can have is from 0 days up to 10,000 days. A partial number of days is allowed; that is, you can specify hours, minutes and so on, as a fraction of a day. 

**Related Information**  

Packing Codes for Date and Time Data