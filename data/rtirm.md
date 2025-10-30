[📋 Table of Contents](../toc.md)

---

# $rtrim

Right trim a string following a pattern. 

$rtrim(Source,Pattern)

## Parameters

  * Sourcestring to be right trimmed. 

  * Patternpattern to remove. It can be a constant string or a syntax string. For more information, see Syntax Strings for Pattern Matching.. 

## Return Values

Trimmed string. 

## Use

Allowed in all Uniface component types. 

## Description

The $rtrim function is used to right trim a string following a pattern. 

     $1="UNIFACExxxx"
    $2 = $rtrim($1,"x")
    ; $2 now contains "UNIFACE"

**Related Information**  

[$ltrim](ltrim.md "Left trim a string following a pattern.")