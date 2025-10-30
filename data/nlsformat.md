[📋 Table of Contents](../toc.md)

---

# $nlsformat

Set or return the current NLS format value, which determines how locale-sensitive data is displayed.

$nlsformat ="nlslocale" | "classic"

Result = $nlsformat

## Arguments

  * nlslocaledisplay data of type Number, Float, Date, Time, and Datetime according to the current locale, if $nlslocale is not set to classic

  * classicignore the locale when displaying locale-sensitive data

## Return Values

Returns the current setting.

## Use

Allowed in all Uniface component types.

## Description

When setting $nlsformat, you can specify a string, field, or variable that evaluates to a string. Setting $nlsformat overrides the value of the $NLS_FORMAT assignment setting, if specified.

When $nlsformat is set to nlslocale: 

  * All display formats for Number, Float, Date, Time, and Datetime data are treated as if an $NLS format has been applied. 

Thus, the display format DIS(zzzP99) becomes DIS($NLS(zzzP99)). In this case, the P representing a decimal point is displayed as a comma if $nlslocale is de_DE, meaning German(Germany), or as a period if the locale is English (United States). 

  * The return values of the Proc functions $number, $date, $clock, and $datim, which parse a string to convert it to the respective data type, are displayed in accordance with the locale. 

Thus, if the value of $datim is 2009122316094200, it is displayed as Dec 23, 2009 4:09:42 PM if the locale is English (United States), and as 23 Dec 2009 16:09:42 if the locale is English (United Kingdom).

## Example: Effect of Locale on Displayed Date

In the following example, when the user selects a locale in the LOCALES field, the Value Changed trigger assigns this value to the $nlslocale and updates the value of the CURRENTDATE field. 

    ;Value Changed trigger of LOCALES
    $nlslocale = LOCALES
    CURRENTDATE = $datim

With the display format (Field Layout) of CURRENTDATE set to DIS($NLS(FULL, DATE)), the following table shows how the date is displayed for some example locales:

Table 1. Effect of Locale on Displayed DatesLocale Code | Locale | Displayed Data  
---|---|---  
en_US  | English (United States) | Wednesday, December 2, 2009   
en_GB | English (United Kingdom) | Wednesday, 2 December 2009  
fr_CA | French (Canada) | mercredi 2 dcembre 2009  
nl_NL | Dutch (Netherlands) | woensdag 2 december 2009  
ja_JP | Japanese (Japan) | 2009年12月2日水曜日  
bg_BU | Bulgarian (Bulgaria) | 02 декември 2009, сряда  
  
Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Language and Locale

Parsing and Displaying Date and Time Data

Display Formats

$NLS_FORMAT

$nlslocale

$number

[$date](date.md "Return the current date or convert the argument to the Date data type.")

[$clock](clock.md "Return the system time or convert the argument to the Time data type.")

[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.")