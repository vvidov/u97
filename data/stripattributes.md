[📋 Table of Contents](../toc.md)

---

# $stripattributes

Return the result of removing character attributes, frames, and rulers from String. 

$stripattributes (String) 

## Arguments

Stringstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string. 

## Return Values

String with character attributes, frames, and ruler removed. 

## Use

Allowed in all components. 

## Description

The $stripattributes function returns the result of removing character attributes (bold, italic, and underline), frames, and rulers from String. 

## Example: Stripping Character Attributes from a Field

The following Proc example shows how character attributes are stripped from a Unifield, so the text can be used in field EDITBOX: 

     MYFIELD = "aaabbb"
    EDITBOX = $stripattributes(MYFIELD) ; EDITBOX contains "aaabbb"

Table 1. History Version |  Change  
---|---  
9.1.01 |  Characters that are not known in the target character set are not stripped from the string (in contrast to Uniface 8).  

**Related Information**  

[$bold](bold.md "Return the result of applying the bold character attribute to a string.")

[$italic](italic.md "Apply the italic character attribute to a string.")

$underline

stripattributes