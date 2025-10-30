[📋 Table of Contents](../toc.md)

---

# $number

Return the value of the numeric part of a string. 

$number (String)

## Parameters

Stringa string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. Valid characters that make up the numeric part of the string are digits, the decimal separator, the thousand separator, and the minus sign. Leading white space (tabs or spaces) is ignored. If the number appears after alphabetic data, it is not converted. 

## Return Values

  * Value of the leading numeric part it encounters in String. 

The actual value returned depends on the locale, as determined by the values of $nlsformat and $nlslocale.

  * 0, if String contains no numeric text, or if it starts with alphabetic text. 

  * If the input of $number is a Numeric or Float with value "", $number will also return "".

## Use

Allowed in all components.

## Description

$number scans an input string from left to right for valid characters. In general , valid characters are digits, the decimal separator, the thousand separator, and the minus sign. 

The $number function recognizes numbers in scientific notation. 

## Locale-Based Processing

The value of $nlsformat determines how $number converts the input string, including the numeric separators it recognizes and how it handles the minus sign and non-numeric characters. 

If $nlsformat is set to nlslocale, it uses the value of $nlslocale to determine the numeric separators. If it is not set or is set to classic, it uses the period as the decimal separator and the comma as the thousands separator. 

Table 1. Effect of $nlsformat on $number  Character  |  $nlsformat="classic"  |  $nlsformat="nlslocale"   
---|---|---  
Decimal separator:  |  Period ( . )  The first occurrence of the decimal separator is considered a valid part of a number; subsequent occurrences of the period and any digits after that are discarded for the conversion. No rounding of decimals takes place. |  Depends on locale.  The first occurrence of the decimal separator is considered a valid part of a number; subsequent occurrences of the decimal separator and any digits after that are discarded for the conversion. The number of digits after the decimal separator is rounded to 3 positions  
Thousand separator : |  Comma ( , )  This character is not considered a valid part of a numberthe comma and everything after that are discarded for the conversion. |  Depends on locale.  The thousand separator is a cosmetic character for display purposes only and is ignoreddigits immediately after this separator are included in the conversion.  
Minus sign:  |  A minus sign ( \- ) at the start of the string, followed by one or more digits results in a negative number.  A minus sign after a digit is ignored.  |  A minus sign ( \- ) at the start of the string followed by one or more digits results in a negative number.  A minus sign after string starting with one or more digits also results in a negative number.  In some arabic locales (e.g. ar_MO), a negative return value is displayed with a trailing minus sign (to the right side of the number)  
Other characters:  |  From the position where Uniface finds this other character, it discards all characters except: 

  * Digits
  * First decimal separator (period)
  * Leading minus sign

If the string does not start with any of these characters, $number  returns 0. |  From the position where Uniface finds this other character, it discards all characters except: 

  * Digits
  * First decimal separator for the locale
  * Leading minus sign
  * Thousand separators for the locale
  * Leading or trailing minus sign 

If the string does not start with any of these characters, $number  returns 0.  
  
## Example: Return Values of $number for Different Locales

The following table lists the output for the given input string based on locale.

Table 2. Return Values of $number for Different Locales . 

  * Classic: $nlsformat="classic" or $nlslocale="classic"

  * United States: $nlsformat="nlslocale"  and $nlslocale="en_US"

  * Germany: $nlsformat="nlslocale"  and $nlslocale="de_DE"

Input String  |  Classic |  United States |  Germany  
---|---|---|---  
Amsterdam |  0  |  0  |  0   
123Amsterdam |  123  |  123  |  123   
Amsterdam123 |  0  |  0  |  0   
1234567  |  1234567  |  1,234,567  |  1.234.567  
123,456  |  123  |  123,456  |  123,456   
123.456  |  123.456  |  123.456  |  123.456   
1234,56  |  1234  |  123,456  |  1.234,56  
123,4567  |  123  |  1,234,567  |  123,457   
123.4567  |  123.4567  |  123.457  |  1.234.667  
1,2,3  |  1  |  123  |  1,2   
1.2.3  |  1.2  |  1.2  |  1  
1.2,3  |  1.2  |  1.23  |  1,23   
12.34,666666666666  |  12.34  |  12.347  |  1.234,667  
23 degrees  |  23  |  23  |  23   
-23 degrees  |  -23  |  -23  |  -23   
23- degrees  |  23  |  -23  |  -23   
23-1 degrees  |  23  |  -23  |  -23   
  
## Using scan and $number 

You can use a combination of the scan statement and $number to extract numeric data that is preceded by alphabetic data, as shown in the following example:

     ; find start of numeric data
    ; string ($1) contains numeric data
    ; save $result (start position of numeric data)
    
    clrmess
    $1 = "Amsterdam123jim"
    scan $1,'#'
    if ($result > 0)
       $3 = $result
    else
       message "%%$1 does not contain numeric data"
       return -1
    endif
    $2 = $number($1[$3])
    putmess "numeric part of %%$1 is %%$2"

Table 3. History Version |  Change  
---|---  
9.6.01 |  Returns "" if the input is a Numeric or Float with value "".  

**Related Information**  

Language and Locale

[$nlsformat](nlsformat.md "Set or return the current NLS format value, which determines how locale-sensitive data is displayed.")

[$nlslocale](nlslocale.md "Set or return the current locale \(language and country\), or locale setting.")

[length](length.md "Return the number of characters in the specified string.")

[$clock](clock.md "Return the system time or convert the argument to the Time data type.")

[$date](date.md "Return the current date or convert the argument to the Date data type.")

[$datim](datim.md "Return the system date and time or convert the argument to the Datetime data type.")