[📋 Table of Contents](../toc.md)

---

# $text

Return the text of a message or help text. 

$text(IDString)

## Parameters

IDStringmessage or help text name; can be the literal name or a string that evaluates to the name. 

## Return Values

  * Text associated with the message IDString. 

  * Text of message 8006, if the message identified by IDString does not exist or cannot be found. 

## Use

Allowed in all Uniface component types.

## Description

$text is commonly used to access messages and help text in UAR files containing \msg\\*.msg files, in uobj.dol, or in UOBJ.TEXT. 

$text uses the current language and library (in $language and $variation) to retrieve the text. If a message or help text cannot be found with the current $language and $variation, Uniface also looks for combinations with language USA and library USYS. 

You can use the function $textexist to determine if a message or help text exists before requesting the text with $text. 

If $text is used in a component that is run on a server, it is the developer's or deployment manager's responsibility to ensure that the referenced texts are available in a UAR or DOL file. 

## Example: Displaying Help Text

The following example displays the string in the message HELPTEXT: 

    ; Help trigger
    help/noborder $text(HELPTEXT),3,4,7,23

If you use a help message naming convention of _Fieldname_ _HLP, you can use the following Proc statement in the model definition of the Help trigger for the field: 

    help $text("%%$fieldname%%%_HLP")

(Of course, you should not use this Proc code in the entity-level Help trigger, since $fieldname is only valid when used in field-level triggers.) 

If you are using a variable that holds _IDString_ , the value in the variable must be substituted in a string. You cannot use the variable name directly. For example: 

    $1 = "9004"
    help $text("%%$1%%%")

**Related Information**  

askmess

help

message

[putmess](putmess.md "Append text to the message frame.")

[$textexist](textexist.md "Return an indication of whether the specified message or help text exists.")

Help (Entity)

Help (Field)