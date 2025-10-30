[📋 Table of Contents](../toc.md)

---

# lowercase

Convert a string to lowercase. 

lowercase Source, Target

## Parameters

  * Sourcecontent to convert to lowercase; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * Targetdestination of converted content; can be a field or variable that can accept a string value. 

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The lowercase statement converts the contents of Source to lowercase, then places the result in Target. 

Conversion is on a character-by-character basis as defined by Unicode.

![Note icon](../images/note_icon.gif)Note: Locale-based processing rules are not applies when using lowecase. If this is desired, use $lowercase.

The following example converts the contents of $1 to lowercase: 

    vString1 = "ABC"
    lowercase vString1, vString2
    
    ; result: vString2 = "abc"

**Related Information**  

[Case Conversion](caseConversion.md "You can use Proc statements and functions to convert string from uppercase to lowercase or from lowercase to uppercase. The default conversion behavior is determined by the values of NLS assignment settings and Proc functions, which control locale-based processing.")

[uppercase](uppercase.md "Convert a string to uppercase.")

[$lowercase](lowercase.md "Convert a string to lowercase.")