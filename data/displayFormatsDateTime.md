[📋 Table of Contents](../toc.md)

---

# Display Formats for Date and Time Data

Display formats for date and time data typically apply a pattern to the data. For example, you can indicate whether you want a short form of the date or a long form, and whether to use space, slashes, or dashes as separators.

If you want to automatically apply the correct names of months and days, and the correct format for a specific locale, you can set the NLS locale using the $NLS_LOCALE assignment setting or $nlslocale Proc function to a specific locale. You can override the behavior specified by NLS locale by setting $NLS_FORMAT or $nlsformat. 

## Date

Table 1. Date Display Formats Display format  |  Explanation   
---|---  
d  |  Day number in one or two digits.   
dd  |  Day number in two digits.   
zd  |  Day number in two digits or one space and one digit.   
aa  |  Two-letter abbreviation for day name.   
AA  |  As aa, but uppercase.   
Aa  |  As aa, but initial letter is capitalized.   
aa*  |  Full day name, lowercase.   
AA*  |  As aa*, but uppercase.   
Aa*  |  As aa*, but initial letter is capitalized.   
AAA  |  Three-letter abbreviation for day name.   
m  |  Month number in one or two digits.   
mm  |  Month number in two digits.   
zm  |  Month number in two digits or one space and one digit.   
mmm  |  Three-letter abbreviation for month, lowercase.   
MMM  |  As mmm, but uppercase.   
mmm*  |  Full month name, lowercase.   
MMM*  |  As mmm*, but uppercase.   
Mmm*  |  As mmm*, but initial letter is capitalized.   
w  |  Week number in one or two digits.   
ww  |  Week number in two digits.   
zw  |  Week number in two digits or one space and one digit.   
yyyy |  Calendar year in four digits.   
yyyy+nnn yyyy-nnn |  Calendar year, plus or minus number for automatic era correction.  
yy  |  Calendar year in two digits.   
xxxx  |  Fiscal year in four digits.   
xxxx+nnn  xxxx-nnn  |  Fiscal year in four digits, plus or minus number for automatic era correction.  
xx  |  Fiscal year in two digits.   
L _code_ |  Number of days, months or years as a linear value, using one of the above codes.   
  
## Example: Date Display Format Examples

Table 2. Date Fields Display Format  |  Displayed (1)  |  Displayed (2)   
---|---|---  
Mmm* d, yyyy  |  March 16, 1995  |  June 2, 2010   
AA, MMM d  |  WED, MAR 16  |  THU, JUN 2   
dd/mm/yy  |  16/03/95  |  02/06/10   
mm/dd/yy  |  03/16/95  |  06/02/10   
d/m/yy  |  16/3/95  |  2/6/10   
zd/zm/yy  |  16/ 3/95  |  2/ 6/10   
dd-mm-yyyy+543 (for Thai era) |  16-03-2538 |  02-06-2662  
  
Table 3. Linear Date Fields Display Format  |  Value  |  Displayed   
---|---|---  
Lzd.yyyy  |  25 December, 1990  |  359.1990   
Ldd.mm.yyyy  |  25 December, 1990  |  25.12.1990   
Ldd.mm.yyyy  |  25 days and 11 months  |  25.11.0   
  
## Time

Table 4. Time Display Formats Display format  |  Explanation   
---|---  
h  |  Hours in one or two digits.   
hh  |  Hours in two digits.   
zh  |  Hours in two digits or one space and one digit.   
n  |  Minutes in one or two digits.   
nn  |  Minutes in two digits.   
zn  |  Minutes in two digits or one space and one digit.   
s  |  Seconds in one or two digits.   
ss  |  Seconds in two digits.   
zs  |  Seconds in two digits or one space and one digit.   
lh  |  Number of hours as linear value.   
ln  |  Number of minutes as linear value.   
ls  |  Number of seconds as linear value.   
t  |  Ticks (1/100 seconds).   
  
## Example: Time Display Format Examples

Table 5. Time Fields Display format  |  Displayed   
---|---  
hh:nn  |  16:15 or 09:05   
h:nn  |  16:15 or 9:05   
hh:nn.ss  |  16:15.2 or 09:05.0   
h:nn.s  |  16:15.2 or 9:05.3   
zh:zm.zs  |  16:15.2 or 9: 5. 3   
  
Table 6. Linear Time Fields Display format  |  Value  |  Displayed   
---|---|---  
Lzzd.zh.zn.zs  |  27 days, 3 hours, 31 minutes  |  27.3.31.0   
Lzzd.zh.zn.zs  |  71 minutes, 29 seconds  |  0.1.11.29   
  
Table 7. Combined Date and Time Fields Display format  |  Displayed   
---|---  
dd MMM yyyy hh:nn:ss  |  2 APR 1991 14:15:39   
  
## $NLS Display Formats for Date and Time

You can apply a locale-based display format to a date or time field using the $NLS format.

On Windows and Windows Mobile, if $nlsLocale  is set to system:

  * For the date, MEDIUM is mapped to SHORT, and FULL is mapped to LONG

  * For the time, all are mapped to SHORT

Table 8. $NLS Display Formats for Date and Time Display Format |  Shorthand Syntax |  Locale |  Result  
---|---|---|---  
$NLS(SHORT) |  DIS($NLS(SHORT)) |  |  SHORT format for the data type and locale  
$NLS(SHORT, DATE) |  DIS($NLS(SHORT, DATE)) |  en_US |  2/23/10  
en_GB |  23/02/2010  
fr_CA |  10-02-23  
$NLS(SHORT, TIME) |  DIS($NLS(SHORT, TIME)) |  en_US |  9:13 AM  
en_GB |  09:13  
fr_CA |  09:13  
$NLS(SHORT, DATIM) |  DIS($NLS(SHORT, DATIM)) |  en_US |  2/23/10 09:13  
en_GB |  23/02/2010 09:13  
fr_CA |  10-02-23 09:13  
$NLS(MEDIUM) |  DIS($NLS(MEDIUM)) |  |  MEDIUM format for the data type and locale  
$NLS(MEDIUM, DATE) |  DIS($NLS(MEDIUM, DATE)) |  en_US |  Feb 23, 2010  
en_GB |  23 Feb 2010  
fr_CA |  2010-02-23  
$NLS(MEDIUM, TIME) |  DIS($NLS(MEDIUM, TIME)) |  en_US |  9:13:33 AM  
en_GB |  09:13:33  
fr_CA |  09:13:33  
$NLS(MEDIUM, DATIM) |  DIS($NLS(MEDIUM, DATIM)) |  en_US en_GB fr_CA |  Feb 23, 2010 23 Feb 2010 09:13:33 2010-02-23 09:13:33  
$NLS(LONG) |  DIS($NLS(LONG)) |  |  LONG format for the data type and locale  
$NLS(LONG, DATE) |  DIS($NLS(LONG, DATE)) |  en_US |  February 23, 2010  
en_GB |  23 February 2010  
fr_CA |  23 fvrier 2010  
$NLS(LONG, TIME) |  DIS($NLS(LONG, TIME)) |  en_US en_UK fr_CA |  9:13:33 AM 09:13:33 09:13:33  
$NLS(LONG, DATIM) |  DIS($NLS(LONG, DATIM)) |  en_US |  February 23, 2010 9:13:33 AM  
en_GB |  23 February 2010 09:13:33  
fr_CA |  23 fvrier 2010 09:13:33  
$NLS(FULL) |  DIS($NLS(FULL)) |  |  FULL format for the data type and locale  
$NLS(FULL, DATE) |  DIS($NLS(FULL, DATE)) |  en_US |  Tuesday, February 23, 2010  
en_GB |  Tuesday, 23 February 2010  
fr_CA |  mardi 23 fvrier 2010  
$NLS(FULL, TIME) |  DIS($NLS(FULL, TIME)) |  en_US |  9:13:33 AM  
en_GB |  09:13:33  
fr_CA |  09:13:33  
$NLS(FULL, DATIM) |  DIS($NLS(FULL, DATIM)) |  en_US |  Tuesday, February 23, 2010 9:13:33 AM  
en_GB |  Tuesday, 23 February 2010 09:13:33  
fr_CA |  mardi 23 fvrier 2010 09:13:33  
$NLS(FormatPattern) |  DIS($NLS(FormatPattern)) For example: DIS($NLS("Aa*, dd-Mmm*-yyyy")) |  en_US |  Tuesday, 23-February-2010  
en_GB |  Tuesday, 23-February-2010  
fr_CA |  Mardi, 23-Fvrier-2010  
  
On Windows and Windows CE (Mobile) , if $NlsLocale  is set to system:

  * For the date, MEDIUM is mapped to SHORT, and FULL is mapped to LONG 

  * For the time, all are mapped to SHORT

## Japanese Era Date Formats

The traditional dating system in Japan as based on the reigns of the emperors. Uniface provides language setups for modern Japanese eras in usource.xml. 

Table 9. Modern Japanese Eras Date | Japanese Era (Kanji) | Japanese Era (Western)  
---|---|---  
1868-1912  |  ![Graphical content.](../images/meiji.gif) | Meiji  
1912-1926  |  ![Graphical content.](../images/taisho.gif) | Taishō  
1926-1989  |  ![Graphical content.](../images/showa.gif) | Shōwa  
1989 to present |  ![Graphical content.](../images/heisei.gif) | Heisei  
  
To display the Japanese era, set the field layout definition to J or JJ. For example: dis(j-mm-dd) displays  ![Graphical content.](../images/heisei.gif)10-08-11 

![Note icon](../images/note_icon.gif)Note: You must have the Kanji font available on your machine. 

**Related Information**  

Display Formats

[Parsing and Displaying Date and Time Data](DateAndTimeParsing.md "When Uniface parses the value of a Date, Time, or Dateline field, it uses either Classic mode or NLS mode, as determined by the $nlslocale and $nlsformat variables.")

Language and Locale

[Defining and Using Language Setups](definingLangugeSetups.md "Language setups allow you to deploy a Uniface application in different languages.")

[$NLS_FORMAT](NLS_FORMAT.md "Set the default behavior for displaying data of type Number, Float, Date, Time, and Datetime.")

[$nlsformat](nlsformat.md "Set or return the current NLS format value, which determines how locale-sensitive data is displayed.")

[$NLS_LOCALE](NLS_LOCALE.md "Set the default locale \(language and country\), or set locale-based processing off, for the application.")

[$nlslocale](nlslocale.md "Set or return the current locale \(language and country\), or locale setting.")