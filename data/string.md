[📋 Table of Contents](../toc.md)

---

# $string

Return a string containing the replacement of each named XML entity in the input parameter string by the character represented by the entity. (XML entities are character mappings; they are not the same as Uniface entities.)

$string(String)

## Parameters

Stringstring that contains zero or more XML entities. The allowed XML entities are:

  * Unicode in decimal or hexadecimal format

  * Selected standard XML character entities

  * Selected Uniface-defined XML character entities

## Return Values

String with the allowed XML character entities replaced by the characters represented by the entities. 

## Use

Allowed in all components. 

## Description

![Note icon](../images/note_icon.gif)Note: The $string Proc function should not be confused with the $string converter used in the $typed function. For more information, see $typed.

The allowed XML entities in $string are described in the following tables.

Table 1. Unicode in decimal or hexadecimal format Format |  Syntax |  Description |  Example  
---|---|---|---  
Decimal |  &#nnnn; |  n is a number: 09. |  $string("&#0065;") returns the string: "A".  
Hexadecimal |  &#xnnnn; |  n is an alphanumeric character: 09 and AF or af. |  $string("&#x0041;") returns the string: "A".  
  
Table 2. Standard XML entities allowed in $string XML entity |  Character |  Description  
---|---|---  
&lt; |  < |  Less than sign   
&gt; |  > |  Greater than sign   
&amp; |  & |  Ampersand   
&apos; |  ' |  Apostrophe  
&quot; |  " |  Quotation mark  
  
Table 3. Uniface-defined XML entities allowed in $string Uniface XML entity |  Character |  Description  
---|---|---  
&uNL; |  CR |  New line   
&uPG; |  FF |  New page  
&uTAB; |  HT |  Tab   
&uALL; |  GOLD * |  Profile character (match 0-n characters)  
&uONE; |  GOLD ? |  Profile character (match any single character)  
&uEQ; |  GOLD = |  Profile character (is equal to)   
&uNOT; |  GOLD ! |  Profile character (logical NOT)  
&uOR; |  GOLD | |  Profile character (logical OR)  
&uAND; |  GOLD & |  Profile character (logical AND)  
&uGT; |  GOLD > |  Profile character (is greater than)  
&uLT; |  GOLD < |  Profile character (is less than)  
&uSEP; |  GOLD ; |  Subfield separator  
  
In the following example, FLD is a String field whose packing code is W*.

    $1=$string("XML has five predeclared entities.") ;0 xml entity
    $2=$string("They are: &lt;, &gt;, &amp;, %\
    &apos;, and &quot;.")                            ;5 xml entities
    FLD="%%$1%%^%%$2"

After executing this Proc, field FLD contains the following:

    XML has five predeclared entities.
    They are: <, >, &, ', and ".

You can generate all characters in the Unicode character set using the $string function. The following Proc generates the 26 uppercase Latin 1 alphabet. FLD is a String field whose packing code is W*.

    $1=65
    $2=""
    while($1 < 91)
       $2="%%$2%%%&#%%$1;"
       $1=$1+1
    endwhile
    FLD=$string($2)

After executing this Proc, field FLD contains:

    ABCDEFGHIJKLMNOPQRSTUVWXYZ

Table 4. History Version |  Change  
---|---  
9.1.01 |  Introduced  

**Related Information**  

Substitution in String Values