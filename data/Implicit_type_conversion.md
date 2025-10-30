[📋 Table of Contents](../toc.md)

---

# Implicit Type Conversion

Uniface implicitly converts the data type whenever necessary, for example, when assignments are made between non-matching data types or when comparing non-matching data types. 

For example, if you assign a string to a Time field, Uniface attempts to convert the string to a Time value: 

     TIMEFIELD = "123456" ;HH:NN:SS, so 12:34:56

Because of the implicit conversion, you do not need to explicitly convert the data. One of the advantages of this functionality is that the following construction is possible: 

     if ("12 jan 2009" < DATEFIELD)

Comparing the string constant with the field DATEFIELD, whose data type is Date, causes Uniface to convert the string to a Date value. You do not need to explicitly convert the string with the $date function. If the implicit conversion is successful, the comparison is valid. 

In some cases, it is better to explicitly convert data:

  * When a variable has no predefined type and the source data is a different type from that required for the destination, it may be necessary to use some of the conversion functions.

  * When testing conditions, you should not rely on implicit type conversion to use strings as if they were Booleans. You should always explicitly state what you are testing for. For example, use if (var1 = "true"), not if (var1).

  * When comparing a number to a string, internally Uniface always uses the period (.) as decimal separator, and ignores the locale defined by NLS settings. In this case, it is better to explicitly convert the string using $number. For example:
        
        variables
          string vString
          numeric vNumber
        endvariables
        $nlslocale = "de_DE"  ; decimal separator is comma
        $nlsformate = "nlslocale"
        
        vString = "5,03"
        vNumber = vString ; vNumber=5
        vNumber = $number(vString) ; vNumber=5.03 
        
        vString = "5.03"
        vNumber = vString ; > 5.03
        vNumber = $number(vString) ; > 503

For more information, see [$number](number.md "Return the value of the numeric part of a string.").

The following table shows how assignments between mixed data types behave:

Table 1. Implicit Type Conversion in Assignments  Target  |  Source  |  Result   
---|---|---  
String  |  Numeric  |  Value converted to String.   
String  |  Date  |  Date converted to _ccyymmdd_.   
String  |  Time  |  Time converted to 00000000 _hhnnsstt_.   
String  |  Datetime  |  Datetime converted to _ccyymmddhhnnsstt_.   
String  |  Boolean  | 

  * If Boolean is TRUE, String is "T". 
  * If Boolean is FALSE, String is "F". 

Numeric  |  String  | 

  * If possible, String converted to Numeric value. 
  * Otherwise, Numeric is 0. 

Numeric  |  Date, Time, Datetime  |  Date, Time, or Datetime converted to a linear number of days.   
Numeric  |  Boolean  | 

  * If FALSE, Numeric is 0. 
  * If TRUE, Numeric is 1. 

Date  |  String  | 

  * If possible, String converted to Date using the default Date Format from the current language setup. 
  * Otherwise, Date is NULL. 

Date  |  Numeric  |  Linear number of days converted to Date.   
Date  |  Time  |  Date is NULL.   
Date  |  Datetime  |  Date part of Datetime value.   
Date  |  Boolean  | 

  * If Boolean is TRUE, Date is 01-jan-1900. 
  * If Boolean is FALSE, Date is NULL. 

Time  |  String  | 

  * If possible, String converted to Time using the default Time Format from the current language setup. 
  * Otherwise, Time is NULL. 

Time  |  Numeric  |  Linear time convert to Time.   
Time  |  Date  |  Time is 00:00:00:00.   
Time  |  Datetime  |  Time part of Datetime value.   
Time  |  Boolean  |  Time is 00:00:00:00.   
Datetime  |  String  | 

  * If possible, String converted to Datetime using the default Datetime format from the current language setup. 
  * Otherwise, Datetime is NULL. 

Datetime  |  Numeric  |  Linear number of days converted to Datetime.   
Datetime  |  Date  |  Time part of Datetime is NULL.   
Datetime  |  Time  |  Date part of Datetime is NULL.   
Datetime  |  Boolean  | 

  * If Boolean is TRUE, Datetime is 01-jan-1900 00:00:00:00. 
  * If Boolean is FALSE, Datetime is 00:00:00:00 (Date part is NULL). 

Boolean  |  String  | 

  * If String starts with 0, F, or N, Boolean is FALSE. 
  * Otherwise, Boolean is TRUE. 

Boolean  |  Numeric  | 

  * If Numeric is 0, Boolean is FALSE. 
  * If Numeric is not 0, Boolean is TRUE. 

Boolean  |  Date, Time, Datetime  | 

  * If Date, Time, or Datetime is NULL, Boolean is FALSE. 
  * If Date, Time, or Datetime is not NULL, Boolean is TRUE. 

**Related Information**  

[Explicit Type Conversion](Explicit_type_conversion.md "The Proc language provides a number of functions that allow you to convert from one data type to another.")