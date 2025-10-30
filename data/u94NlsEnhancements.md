[📋 Table of Contents](../toc.md)

---

# Uniface 9.4: NLS Enhancements

Uniface 9.4 introduces processing rules for formatting, sorting, and searching data that are based on the language variation used in a given country. 

A language such as English, French, or Arabic can be spoken in many countries, but each country will have its own conventions for expressing numbers, currency, date and time. For example: 

Table 1. Effect of Locale on Data DisplayLocale Code | Locale | Currency and Numeric Separators | Date | Time  
---|---|---|---|---  
en_US  | English (United States) | $12,345.67 | Wednesday, December 2, 2009  | 4:08:42 PM  
en_GB | English (United Kingdom) | 12,345.67 | Wednesday, 2 December 2009 | 16:08:42  
fr_FR | French (France) | 12 345,67  | mercredi 2 dcembre 2009 | 16:08:42  
fr_CA | French (Canada) | 12 345,67 $ | mercredi 2 dcembre 2009 | 16:08:42  
nl_NL | Dutch (Netherlands) |  12.345,67 | woensdag 2 december 2009 | 16:08:42  
ja_JP | Japanese (Japan) | ￥12,346 | 2009年12月2日水曜日 | 16:08:42  
bg_BU | Bulgarian (Bulgaria) | 12 345,67 лв. | 02 декември 2009, сряда | 16:08:42  
  
The characters used also affect the sort order and the way they are converted between upper and lower case. For example, diacritical symbols may be ignored or applied when sorting, depending on the language and region. 

Prior to Uniface 9.4.01, Uniface used the language, date and time as set by the operating system when displaying, interpreting, storing, and retrieving data. With Uniface 9.4, you can explicitly set the locale and time zone to use. Uniface can then use this information to apply locale-based processing rules, or not (keeping the pre-9.4 behavior). 

![Note icon](../images/note_icon.gif)Note: 

Setting the locale has no effect when retrieving using order by. This is done by the database.

On Windows, setting the TZ environment variable now affects the date returned by $date and $datetime. To ensure that the date and time data used by Uniface is in sync with Windows, set $NLS_TIME_ZONE to System.

Uniface can now:

  * Format numeric, floating point, and date and time data to conform to the conventions (including currency) of the language and country (that is, the locale). 

  * Detect the client locale and time zone, and handle differences between client and server time zones.

  * Sort entities, lists, and hitlists using the sorting conventions of the locale

  * Apply locale-based rules for case-related pattern-matching (searching) and data conversion

Table 2. NLS Enhancements Enhancement |  Impact |  More Information  
---|---|---  
Locale-based processing |  You can set a specific locale in the assignment file or in Proc, or enforce pre-9.4 behavior. |  [Language and Locale](LanguageAndLocale.md "The language of an application is associated not only with a character set, but with regional conventions for sorting, for expressing numbers, currency, date and time, and so on. The combination of language and region is known as locale.")  
External and internal time zones |  You can set the current external and internal time zone, or enforce pre-9.4 behavior. Uniface can automatically convert between the local client time and the time on the server. |  [Time Zones](TimeZones.md "When handling date and time data, Uniface assumes the date and time are given in the local time zone as defined on the system where processing occurs. You can override this assumption by explicitly defining external and/or internal time zones using Proc and assignment settings.")  
Locale-based sorting |  You can determine whether to take locale into account when sorting data. This can affect the sort order of characters amd diacriticals. |  [Sorting Based on Locale](localBasedSorting.md "You can sort data in Proc using several Proc statements and functions. The default sort order is determined by the data type of the data and the values of NLS settings.")  
Enhanced pattern matching in syntax strings |  Syntax strings have been enhanced to support modes, which enable improved case-sensitive and case-insensitive pattern matching |  [Syntax Strings for Pattern Matching](Syntax_string_constants.md "Uniface enables you to determine if the data in a string value matches a desired pattern using syntax strings. A syntax string is a group of characters and syntax codes \(#, *, &, @, ~, ?, \(, \), %, and ^\) enclosed in single quotation marks \('\).") [$syntax](syntax.md "Convert a string to a syntax string.")  
Enhanced display formats |  New NLS display formats have been added to support locale-based display of data with data types Numeric, Floating decimal, Date, Time, and Datetime. |  [Display Formats](displayFormats.md "Display formats control how the data is formatted when it is displayed. For example, you may want the date to displayed according to the conventions of the current language and country, or specify the character to be used as the decimal indicator in numbers.")  
Locale-based case conversion |  When converting strings between uppercase and lowercase, Uniface can support case conversion rules based on locale, such as converting a Turkish dotted I to a dotted uppercase I, or converting a single character to multiple characters, for example, converting the German lowercase  to uppercase SS.  |  [Case Conversion](caseConversion.md "You can use Proc statements and functions to convert string from uppercase to lowercase or from lowercase to uppercase. The default conversion behavior is determined by the values of NLS assignment settings and Proc functions, which control locale-based processing.")  

**Related Information**  

[Uniface 9.4: Changes in Assignment Settings](u94changesInAssignments.md "A number of changes have been made to assignment settings.")

[Uniface 9.4: Changes in Proc](u94changesInProc.md "New Proc instructions have been added and existing Proc has been enhanced.")