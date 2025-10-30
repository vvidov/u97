[📋 Table of Contents](../toc.md)

---

# $rscan

Find a substring within a string, starting from the end of the string. 

$rscan (Source, SearchFor)

## Parameters

  * Sourcestring in which the substring needs to be found. 

  * SearchForsubstring to search for. SearchFor can be a constant string or a syntax string with a maximum length of 256 characters. 

## Return Values

Position of the substring within the string. 

## Use

Allowed in all Uniface component types. 

## Description

The $rscan function looks for a string or a pattern in a string starting from the end of the string.

The following example finds the first occurrence of literal o in the source string, when scanning from right to left. 

     vOutput = $rscan("look for o", "o")
    ; vOutput = 10

The following example finds the literal string quick in the source string. 

     OUTPUT = $rscan ("The quick brown fox", "quick")
    ; OUTPUT = 5

The following example finds a number (using the syntax string "#") in the source string. It returns the position of first number it encounters when scanning from right to left.

     vOutput = $rscan ("The 1st quick brown fox came 2nd.", $syntax("#"))
    ; OUTPUT = 30

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

$scan