[📋 Table of Contents](../toc.md)

---

# Field Syntax Definitions

You can use formats, allowed characters and shorthand codes in field syntax definitions. 

## Entry Format

Enter a syntax string in the Format field. 

Table 1. Syntax Codes for Pattern Matching Syntax code  |  Explanation   
---|---  
# |  One digit (0-9)   
#* |  0-n digits   
& |  One letter (A-Z, a-z)   
&* |  0-n letters   
@ |  One letter, digit, or underscore (_)   
@* |  0-n letters, digits, or underscores   
Extended Characters. These are determined by the value of the $EXTENDED_SYNTAX assignment setting. Default is the full Unicode character set.   
~& |  One extended letter.   
~&* |  0-n extended letters  
~@ |  One extended letter, digit, or underscore (_)  
~@* |  0-n characters, extended letters, digits, or underscores  
ASCII Characters  
? |  One ASCII character   
?* |  0-n ASCII characters   
A through Z |  That letter, in uppercase   
a through z |  That letter, in uppercase or lowercase   
x |  The ASCII character x, except the syntax codes (#, *, &, @, ~, ?, (, ), %, and ^)   
%x |  The ASCII character x, with no special meaning   
(any) | The syntax string (variable or constant) contained in parentheses is optional. A syntax check is done only if data is present.   
%%^  |  Carriage return or line feed.  ![Note icon](../images/note_icon.gif)Note: This code is allowed only to define entry formats in a field's syntax definition. It is not used in Proc pattern matching.   
  
Table 2. Examples of Entry Formats Entry format  |  Allowed  |  Not allowed   
---|---|---  
#* | 1000 [nothing]  12 12314567 | 1,000 0000.0 34 456 10A  
?*%* |  Any text with an asterisk (*) as the last character.  |  Text without an asterisk as the last character.   
#*.## | 1000.00 0.50 .50 10.53 | 1,000.00  0.5 0.510 1000,50  
Mr. Smith | MR. SMITH Mr. Smith MR. Smith Mr. SMitH | mr. smith Mr.Smith MR. Smith Mr. Jones  
(###) ###-#### | 404 396-3040 396-3040 | (404) 396-3040 41 396-3040 396 3040  
%(###%) ###-#### | (404) 396-3040 | 404 396-3040 396-3040 (404)396-3040  
@* | Smith1 Smith_Jones 12345X2 | Smith? Mr. Smith 12345*2  
# ##-& | 1 23-a | 123-a 1 23-a 1 23 - a  
#*?## | 123,45 0.30 a30 121/33 | 12345 .3 ,300 123.300  
%# | # |  Anything else   
(J)(N)(.) | J N . |  Anything else   
  
## Characters Allowed 

Table 3. Characters Allowed for Field SyntaxCharacters Allowed  | Syntax Shorthand Code | Explanation  
---|---|---  
Digits | DIG | 0-9  
Numbers | NUM | 0-9, . + -  
ASCII | ASC | Unicode range 07F   
Extended ASCII | MUL | Unicode range 0FF  
Full character range (Default) | FUL | Determined by [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).")  
  
Table 4. Characters Allowed per Data Type. 

The data type for a field affects what options are available in the Characters Allowed field. Each valid option in the following table is indicated by a bullet (). Each default option is indicated by a double bullet (). 

Characters Allowed  |  Uniface Data Type   
---|---  
S  |  R  |  N  |  F  |  D  |  LD  |  T  |  LT  |  E  |  LE  |  B   
Digits only  |  |  |  |  |  |  |  |  |  |  |   
Numbers only  |  |  |  |  |  |  |  |  |  |  |   
ASCII only  |  |  |  |  |  |  |  |  |  |  |   
Extended ASCII  |  |  |  |  |  |  |  |  |  |  |   
Full character set  |  |  |  |  |  |  |  |  |  |  |    
  
## Data Clean-Up

The following table shows the data clean-up options for a syntax definition. (To see these options, click the More button on the Define Field Syntax dialog): 

Table 5. Data Clean-Up Options Field  |  Action   
---|---  
Leading Spaces |  Delete spaces before the first non-space character.   
Leading Zeros |  Delete zeros before the first nonzero character.   
Leading Control |  Delete nonprinting control characters before the first non-control character in the data, except for carriage returns, form feeds, line feeds, tabs and vertical tabs.   
Control |  Delete carriage returns, form feeds, line feeds, tabs and vertical tabs, wherever they are in the data.   
Text Control |  Delete nonprinting control characters except for carriage returns, form feeds, line feeds, tabs and vertical tabs, wherever they are in the data.   
Trailing Control |  Delete nonprinting control characters after the last non-control character in the data, except for carriage returns, form feeds, line feeds, tabs and vertical tabs.   
  
## Shorthand Codes

The following rules apply when entering shorthand codes for syntax definitions: 

  * The maximum number of characters allowed is equal to 31. 

  * Separate codes with a comma (,). 

The following table shows the valid shorthand codes: 

Table 6. Shorthand Codes for Field Syntax Code  |  Description   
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
  
## Field Syntax Settings for the Web

The following table shows the syntax codes you can use in syntax strings for server page fields. 

Table 7. Field Syntax Settings for the Web Code  |  Description  |  When checked  |  Action  |  Remarks   
---|---|---|---|---  
ENT  |  Entry format  |  Leaving field  |  Message  |    
LOW  |  Lowercase  |  Leaving field  |  Convert to lowercase  |  In the web environment, alphabetic characters are not converted to lowercase until you leave the field.   
UPC  |  Uppercase  |  Leaving field  |  Convert to uppercase  |  In the web environment, alphabetic characters are not converted to uppercase until you leave the field.   
NED  |  No edit  |  Changing field  |  Message  |  An input field (edit box) is not displayed as an input field, but as a fixed text field. There is no distinction between a NED edit box field and a label field.   
DIM  |  Disable  |  Changing field  |  Message  |  An input field (edit box) is not displayed as an input field, but as a fixed-text field with the strike attribute.   
HID |  Hide field (no display, no edit, and no prompt) |  Changing field |  Message |  If the server page has a record layout, associated labels will also be hidden.   
MAN  |  Mandatory  |  Leaving field  |  Message  |    
LEN  |  Min/max length  |  Leaving field  |  Message  |    
BRM  |  Match brackets  |  Leaving field  |  Message  |    
DIG  |  Digits only  |  Leaving field  |  Message  |    
NUM  |  Numbers only  |  Leaving field  |  Message  |    
ASC  |  ASCII only  |  Leaving field  |  Message  |    
MUL  |  ISO Latin-1 only  |  Leaving field  |  Message  |    
RCS  |  Replace contiguous spaces  |  Leaving field  |  Replace contiguous spaces with single space  |    
DLS  |  Delete leading spaces  |  Leaving field  |  Remove leading spaces  |    
DLZ  |  Delete leading zeros  |  Leaving field  |  Remove leading zeros  |  In Uniface, this syntax setting changes in the internal value but does not always change the displayed value. In the web environment, the DLZ setting changes the displayed value only, because there is no internal value.   

**Related Information**  

Field Syntax

____________________

1|  MAN influences both the field syntax (data entry) and the field interface (DBMS). It causes a runtime field syntax check, to ensure that the enduser doesn't leave the field empty. It also instructs the DBMS connector that the field is mandatory ("NOT NULL" in SQL terms).  
---|---  
2|  NDI is a static property. It can only be set before the Proc edit statement is executed.  
---|---  
3|  If you use the NED or NPR shorthand codes, a user can still give focus to a field, and activate the Detail and Help triggers. To prevent a user from giving focus to a field, use the DIM syntax.  
---|---  
4|  If YIME and NIME are not specified, the IME is started according to the [AutoImeOpen](AUTOIMEOPEN.md "Enable the Input Method Editor \(IME\) for string fields for which the input mode has not been explicitly defined \(by the field syntax YIME \(IME on\) or NIME \(IME off\)\).") INI file setting. If YIME or NIME is specified, it overrides the AUTOIMEOPEN setting.  
---|---