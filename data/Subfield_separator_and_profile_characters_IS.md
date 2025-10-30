[📋 Table of Contents](../toc.md)

---

# Subfield Separator and Profile Characters 

Uniface uses part of the reserved area of each meta character set (that is, the first 32 characters plus the last character) to store characters with special meaning within Uniface. 

These include: 

  * Subfield separator 

  * Profile characters 

  * Maybe characters, that is, those characters which are sometimes treated as profile characters, depending on the context 

Literal characters corresponding to profile characters are part of the Font 0 character set. 

Table 1. Uniface subfield separator, profile characters, and maybe characters Character  |  Font  |  Decimal  |  Meaning   
---|---|---|---  
Subfield separator:  
GOLD ;  |  0  |  027  |  Subfield separator.   
Profile characters:  
GOLD *  |  0  |  016  |  0 through n characters.   
GOLD ?  |  0  |  017  |  Any single character.   
GOLD =  |  0  |  018  |  Equals.   
GOLD > |  0  |  019  |  Greater than.   
GOLD < |  0  |  020  |  Less than.   
GOLD !  |  0  |  021  |  Logical NOT.   
GOLD & |  0  |  022  |  Logical AND.   
GOLD |  |  0  |  023  |  Logical OR.   
Maybe characters1:   
*  |  1  |  016  |  Asterisk, or 0 through n characters.   
?  |  1  |  017  |  Question mark, or any single character.   
=  |  1  |  018  |  Equals sign, or equals.   
> |  1  |  019  |  Greater than sign, or greater than.   
< |  1  |  020  |  Less than sign, or less than.   
!  |  1  |  021  |  Exclamation point, or logical NOT.   
& |  1  |  022  |  Ampersand, or logical AND.   
|  |  1  |  023  |  Vertical bar, or logical OR.   
  
## GOLD as a Character

The GOLD character is an escape character that is displayed as a middle-dot character (by default). When a profile character, such as GOLD *, is stored in a field, the field will contain the GOLD character followed by a '*' character. In a unifield, the profile character GOLD * is displayed as a highlighted '*'; in an edit box, it is displayed as a middle-dot followed by a '*' character. 

The same applies for the middle-dot character itself. In a unifield, the character is displayed as a middle-dot character, but in an edit box as two middle-dots; one for specifying the escape character and another for the middle-dot character itself. When the middle-dot character is saved into a field of a database, the character is stored as one middle-dot character. 

To type the middle-dot character in the Proc box of the Trigger Editor or Component Editor, you must type it twice, otherwise the character will disappear when the Proc box is refreshed. Uniface will process the twice-typed middle-dot as one character. The same applies for entering the middle-dot character in an edit box. 

You can specify the value of the prefix character used for displaying profile characters in widgets (not Unifields) using the PROFILE setting in the .ini file. For more information, see [Profile](PROFILE.md "Determines the prefix character used when displaying profile characters in widgets \(but not Unifields\).").

____________________

1|  Combinations of maybe characters (such as <> or >< or !=) can be used in Uniface, but cannot be stored.   
---|---