[📋 Table of Contents](../toc.md)

---

# Field Syntax Shorthand

Field syntax definition consisting of shorthand codes

Attribute | Value  
---|---  
Physical Property Name| U_SYN  
Property Type| single-line string  
  
## Description

Shorthand codes summarize the field syntax definitions, including formatting, data checking, and component field properties. 

You can enter the shorthand code directly, or assemble it by clicking the >> button and selecting the desired values. 

When entering shorthand codes for syntax definitions: 

  * The maximum number of characters allowed is equal to 31. 

  * Separate codes with a comma (,). 

Table 1. Shorthand Codes for Field Syntax Code  |  Description   
---|---  
ASC |  ASCII, in Unicode range 00-7F  
BRM |  Check that brackets match.  
DIG |  Digits only (0-9)  
DIM |  Dim field. No edit and no prompt  
DLC |  Delete leading control characters.  
DLS |  Delete leading spaces.  
DLZ |  Delete leading zeros.  
DTC |  Delete trailing control characters.  
ENT (syntax code)  |  Entry format  If you use the ENT shorthand code for data entry, use the ENT(DMY) format if you want 4-digit year input (for example, 01-01-1997). The format ENT(YMD) only permits the entry of two digits (for example, 97-01-01).  
FUL |  Dependent on [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).")  
HID |  Hide field. No display, no edit and no prompt. (Not valid in character mode environments.)   
JMP |  Auto jump  
LEN(n-m)  |  Length of field or subfield: n = minimum, m = maximum  The LEN function counts the number of characters in a field. However, when the LEN function is used for a numeric field, leading zeros are not counted.  
LOW |  All lowercase  
MAN |  Mandatory field (minimum length of one). 1  
MOD(n)  |  Use checkdigit modulo number n  
MUL |  Extended ASCII characters (Unicode range 00-FF).  Not valid for data types Number, Float, Date, and Time.  
NBLD |  Bold not allowed. Used only for unifields.  
NCR |  Carriage return not allowed in unifield. Only one-line field allowed.   
NDCC |  Do not delete any control characters.  
NDCX |  Do not delete text control characters.   
NDI |  Do not display the contents of this field. 2  
NDLC |  Do not delete leading control characters.  
NDLS |  Do not delete leading spaces.  
NDLZ |  Do not delete leading zeroes.  
NDTC |  Do not delete trailing control characters.  
NED |  Non-editablte; no edit is allowed in this field.3  
NGLD |  Gold characters not allowed  
NIME4 |  Switch to direct input mode in the Input Method Editor when focus moves to the string field.  
NITA |  Italics not allowed. Used only for unifields.  
NPR |  Do not prompt this field.3  
NUM |  Numbers only (0-9, . + -)  
NUND |  Underlining not allowed. Used only for unifields.  
OVS |  Overstrike. Used only for unifields.  
RCS |  Replace contiguous spaces with one space.   
REP(n-m)  |  Repetition of subfield: n = minimum, m = maximum  
UPC |  All uppercase  
YBLD |  Bold allowed. Used only for unifields.  
YCR |  Carriage returns allowed in unifields.  
YDCC |  Delete all control characters.  
YDCX |  Delete all text control characters.  
YGLD |  Gold characters allowed  
YIME4 |  Switch to the language-specific input mode in the Input Method Editor when focus moves to the string field.  
YITA |  Italics allowed. Used only for unifields.  
YUND |  Underlining allowed. Used only for unifields.  
  
____________________

1|  MAN influences both the field syntax (data entry) and the field interface (DBMS). It causes a runtime field syntax check, to ensure that the enduser doesn't leave the field empty. It also instructs the DBMS connector that the field is mandatory ("NOT NULL" in SQL terms).  
---|---  
2|  NDI is a static property. It can only be set before the Proc edit statement is executed.  
---|---  
3|  If you use the NED or NPR shorthand codes, a user can still give focus to a field, and activate the Detail and Help triggers. To prevent a user from giving focus to a field, use the DIM syntax.  
---|---  
4|  If YIME and NIME are not specified, the IME is started according to the [AutoImeOpen](AUTOIMEOPEN.md "Enable the Input Method Editor \(IME\) for string fields for which the input mode has not been explicitly defined \(by the field syntax YIME \(IME on\) or NIME \(IME off\)\).") INI file setting. If YIME or NIME is specified, it overrides the AUTOIMEOPEN setting.  
---|---