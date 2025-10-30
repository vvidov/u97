[📋 Table of Contents](../toc.md)

---

# Display Formats

Display formats control how the data is formatted when it is displayed. For example, you may want the date to displayed according to the conventions of the current language and country, or specify the character to be used as the decimal indicator in numbers.

DIS ( Format )

DIS ( $NLS ( NlsFormat))

## Arguments

  * Formatcode or pattern that defines the formatting applied to the data. 

  * NlsFormatkeyword or display format pattern that defines the NLS formatting to be applied to the data. 

## Description

You can specify the display format in the Layout of a Field or Field Template definition.

The formatting applied depends on the data type of the field. For numeric, float, date, time, and datetime data, the NLS settings in effect also influence the formatting. For more information, see NLS Display Formats.

For details on the display formats available for each data type, see:

  * [Display Formats for Boolean Data](displayFormatsBoolean.md "When defining the layout of fields with data type Boolean, you can specify the value to be displayed.")

  * [Display Formats for Strings](displayFormatsString.md "When defining the layout of fields with data type String, it is possible, although not usual, to apply a display format.")

  * [Display Formats for Numeric and Float Data](displayFormatsNumericFloat.md "When defining the layout of numeric and floating point decimal fields, you can apply a wide variety of display formats.")

  * [Display Formats for Date and Time Data](displayFormatsDateTime.md "Display formats for date and time data typically apply a pattern to the data. For example, you can indicate whether you want a short form of the date or a long form, and whether to use space, slashes, or dashes as separators.")

**Subtopics**

  * NLS Display Formats  
For Numeric, Float, Date, Time, and DateTime data, the formatting rules that are applied depend on the NLS settings.
  * [Display Formats for Boolean Data](displayFormatsBoolean.md)  
When defining the layout of fields with data type Boolean, you can specify the value to be displayed.
  * [Display Formats for Strings](displayFormatsString.md)  
When defining the layout of fields with data type String, it is possible, although not usual, to apply a display format.
  * [Display Formats for Numeric and Float Data](displayFormatsNumericFloat.md)  
When defining the layout of numeric and floating point decimal fields, you can apply a wide variety of display formats.
  * [Display Formats for Date and Time Data](displayFormatsDateTime.md)  
Display formats for date and time data typically apply a pattern to the data. For example, you can indicate whether you want a short form of the date or a long form, and whether to use space, slashes, or dashes as separators.

**Related Information**  

Language and Locale

Field Layout Definitions

[$format](format.md "Return or set data for formatting.")