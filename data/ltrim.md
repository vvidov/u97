[📋 Table of Contents](../toc.md)

---

# $ltrim

Left trim a string following a pattern. 

$ltrim(Source,Pattern)

## Parameters

  * Sourcestring to be left trimmed. 

  * Patternpattern to remove. It can be a constant string or a syntax string. For more information, see Syntax Strings for Pattern Matching.. 

## Return Values

Trimmed string. 

## Use

Allowed in all Uniface component types. 

## Description

The $ltrim function is used to left trim a string following a pattern. 

     $1="xxxxUNIFACE"
    $2 = $ltrim($1,"x")
    ; $2 now contains "UNIFACE"

**Related Information**  

$rtrim