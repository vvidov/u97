[📋 Table of Contents](../toc.md)

---

# Display Formats for Numeric and Float Data

When defining the layout of numeric and floating point decimal fields, you can apply a wide variety of display formats.

Display formats for numeric data typically apply a pattern to the data. For example, you can define the number of digits before or after the decimal point, put a currency symbol in front (or behind the value), or define whether the decimal and thousand separators should be commas or periods.

If you want to automatically apply the correct separators and currency for a locale, you can set the NLS locale using the $NLS_LOCALE assignment setting or $nlslocale Proc function to a specific locale. You can override the behavior specified by NLS locale by setting $NLS_FORMAT or $nlsformat. 

For example, if $NLS_LOCALE is set to en_gb, that is English(United Kingdom), and you do not want the formatting of numeric and floating point fields to be affected by the locale, you can set $NLS_FORMAT to classic. 

## $NLS Display Formats for Numeric and Float

Setting NLS display formats applies the conventions regarding plus, minus, digits, decimal separator, thousand separator, and currency symbol that are applicable to the current locale. 

Table 1. $NLS Formats for Numeric and Float Display Format Code |  Meaning |  Shorthand Code |  Input |  Locale |  Result  
---|---|---|---|---|---  
$NLS(NUMERIC) |  Use the decimal and thousand separators appropriate to the locale |  DIS($NLS(NUMERIC)) |  123456789.123 |  English (United States) |  123,456,789.123  
Dutch (Netherlands) |  123.456.789,123  
French (Canada) |  123 456 789.123  
$NLS(CURRENCY) |  Display the currency symbol, before or after the data, depending on the locale  |  DIS($NLS(CURRENCY)) |  1234567.89 |  English (United States) |  $ 123,456,789.12  
Dutch (Netherlands) |   1.234.567,89  
French (Canada) |  1 234 567,89 $  
$NLS(FLOAT) |  Displays the decimal separator appropriate to the locale |  DIS($NLS(FLOAT)) |  1234567.89 |  English (United States) |  1.234567891234E8  
Dutch (Netherlands) |  1,234567891234E8  
French (Canada) |  1,23456789E6  
$NLS(FormatPattern) |  Numeric/Float display format, such as zz99p99. |  DIS($NLS(9,999,999p99)) |  1234567.89 |  English (United States) |  1,234,567.89  
Dutch (Netherlands) |  error  
French (Canada) |  error  
  
## Standard Display Formats

The standard Uniface display formats explicitly apply a pattern of digits (with or without leading and trailing zeros), plus and minus signs, decimal location, separators. If $NLS_FORMAT (or $nlsformat) is set to nlslocale, and $NLS_LOCALE (or $nlslocale) specifies a locale (language and country) or system, the standard display formats are treated as $NLS ( Pattern). 

Table 2. Display Formats for Fields with the Data Type Numeric or Float Display Format Code |  Meaning  |  Example  
---|---|---  
Shorthand Code |  Input |  Result  
9  |  Digit or leading/trailing zero.  |  DIS(99999) |  00123 |  00123  
123 |  123  
12345 |  12345  
123456 |  error: "too much data"   
-123 |  error: "illegal numeric"   
123.45 |  12345 (no point defined)   
z  |  Digit, suppressed zeros (after decimal) if leading or trailing.  |  DIS(zzzzz) |  00123 |  123  
|  |  |  123 |  123  
|  |  |  12345 |  12345  
|  |  |  123.45 |  12345  
|  |  |  123456 |  error: too much data  
|  |  |  -1234 |  error: illegal numeric  
\+  |  \+ to left or right if value is positive (>0).  |  DIS(+zzzzz) |  123 |  +123  
|  |  |  -123 |  123  
\-  |  \- to left or right if value is negative (<0).  |  DIS(-zzzzz) |  123 |  123  
|  |  |  -123 |  -123  
|  |  DIS(zzzzz-) |  123 |  123  
|  |  |  -123 |  123-  
B  |  Spaces for suppressed zeros, minus (-) and plus (+) signs.  |  DIS(Bzzzzz) |  123 |    123  
|  |  |  01234 |   1234  
|  |  DIS(-zzzzzB) |  123 |     123  
|  |  |  -123 |  -  123  
|  |  DIS(-Bzzz99 ) |  -123 |  \- 123  
|  |  |  1234 |  1234  
|  |  DIS(B-zzz99) |  -123 |  -123  
|  |  |  1234 |  1234  
P  |  Fixed decimal point.  |  DIS(999P99) |  123 |  123.00  
|  |  |  123.45 |  123.45  
|  |  |  12.3 |  012.30  
|  |  |  1234.5 |  error: too much data  
|  |  |  123.456 |  error: too much data  
|  |  DIS(zzz9P9zzzz ) |  123 |  123.0  
|  |  |  .8970 |  0.897  
|  |  |  012.120 |  12.12  
K  |  Fixed decimal comma.  |  DIS() |  |   
|  |  |  |   
.  |  Layout decimal point.  |  DIS( zzz.zz.zzz ) |  12345678 |  123.45.678  
|  |  |  12345 |  12.345  
|  |  |  1.234 |  1.234  
|  |  |  123.45.67 |  123.45.67   
,  |  Layout decimal comma.  |  DIS( zzz,zz,zzz ) |  12345678 |  123,45,678  
|  |  |  12345 |  12,345  
|  |  |  1,234 |  1,234  
|  |  |  123,45,67 |  123,45,67   
$ |  Dollar sign ($)  If defined in $NLS(Pattern) the $ is replaced by the locale currency symbol. |  DIS($z,zzz,zz9P9z) |  1234567.89 |  $ 1,234,568.0  
w {.d }e |  The value in w number of characters, in exponential notation, such that it appears as follows: 

  1. If Value< 0, a leading minus sign (-) indicating the sign of the value. 
  2. One digit to the left of the decimal point. 
  3. Decimal point (.) 
  4. Maximum of w  digits to the right of the decimal point, if both w and the available precision allow. (If w  is 0 or omitted, all the available characters are used to display as many of the digits of precision as possible.) 
  5. e
  6. Plus sign (+) or minus sign (-), indicating the sign of the exponent (power of 10) 
  7. The exponent (in at least two and up to four digits). To allow space for the extra characters, the width, w, should be at least d+7. 

|  DIS(12.5e) |  123.45 |  1.23450e+02  
-123.45 |  -1.23450e+02  
.9876 |  9.87600e-01  
|  123456789 |  1.234567e+08  
DIS(9e) |  123.45 |  1.235e+02  
|  -123.45 |  -1.23e+02  
DIS(e) |  123.45 |  1.234500e+02  
-123.45 |  -1.23450e+02  
.9876 |  9.876000e-01  

**Related Information**  

Display Formats

Language and Locale