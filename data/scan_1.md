[📋 Table of Contents](../toc.md)

---

# scan

Scans a field or variable for a specified profile and returns the starting position of the profile. 

scan String, Profile

## Parameters

  * Stringstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. If the String to be scanned is a Date, Time, or Datetime field, Uniface first converts the value to a string according to the default format from the language setup before performing the scan. 

  * Profilestring or syntax string, with a maximum length of 256 characters, that contains the profile to be matched. A string in Profile can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. A syntax string is enclosed in single quotation marks (' '). 

## Return Values

No effect on $status. 

Table 1. Values returned by scan in $result Value  |  Meaning   
---|---  
>0  |  Starting position in String of the first match.   
0  |  Profile not found or String is an empty string ("").   
  
## Use

Allowed in all Uniface component types.

## Description

The scan statement returns to $result the position of the first character of String that matches the Profile provided. (The first character of a string is at position 1.) 

## Profile

If a string is provided for Profile, scan looks for an exact match for Profile in String, and not just a pattern. Lowercase is seen as lowercase, and uppercase as uppercase. 

If a syntax string is provided for Profile, lowercase is seen as both uppercase and lowercase, and uppercase is seen as uppercase only. 

You can also use $syntax to specify that Profile is a syntax string. Use $syntax to perform case-insensitive scans when the string contains diacritics (for example an umlaut). 

If no character attributes (bold, underline, and so on) are specified in the profile string, Uniface ignores them. In this case, abc (bold) is the same as abc (not bold). The asterisk wildcard (*) in Uniface stands for 0-_n_ characters, so spaces also qualify in the syntax check. However, one asterisk in the syntax string causes Uniface to check only the following 32 characters. 

The following examples show different ways of using the scan statement: 

     $1 = "Nibble1"
    NAME = "Myrtle"
    scan $1,"bbl" ; $result = 3
    scan $1,"house" ; $result = 0 (string not found)
    scan $1,'#' ; $result = 7 (first number in string)
    scan NAME,"yr*e" ; $result = 0
    ; (syntax strings must be in single quotes)
    scan NAME,'yr*e' ; $result = 2 (syntax strings allowed)
    scan $1, NAME[5,6] ; $result = 5 (scan $1, "le")
    $2="schn"
    scan $2, $syntax("h*") ; $result=3

**Related Information**  

[length](length_1.md "Return the number of characters in the specified string.")

[$syntax](syntax.md "Convert a string to a syntax string.")

[$scan](scan.md "Find a substring within a string.")