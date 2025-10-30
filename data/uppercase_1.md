[📋 Table of Contents](../toc.md)

---

# uppercase

Convert a string to uppercase. 

uppercase Source, Target

## Parameters

  * Sourcecontent to convert to uppercase; can be a string, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

  * Targetdestination of converted content; can be a field or variable that can accept a string value. 

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The uppercase statement converts the contents of Source to uppercase, then places the result in Target. 

Conversion is on a character-by-character basis as defined by Unicode.

![Note icon](../images/note_icon.gif)Note: Locale-based processing rules are not applies when using uppercase. If this is desired, use $uppercase.

The following example converts the contents of vString1 to uppercase: 

    vString1 = "abc"
    uppercase vString1, vString2
    ;Result: : vString2 = "ABC"

**Related Information**  

[Case Conversion](caseConversion.md "You can use Proc statements and functions to convert string from uppercase to lowercase or from lowercase to uppercase. The default conversion behavior is determined by the values of NLS assignment settings and Proc functions, which control locale-based processing.")

[lowercase](lowercase_1.md "Convert a string to lowercase.")

[$uppercase](uppercase.md "Convert a string to uppercase.")