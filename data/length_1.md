[📋 Table of Contents](../toc.md)

---

# length

Return the number of characters in the specified string. 

length String

## Parameters

Stringstring, or a field (or indirect reference to a field), a variable, or a function that evaluates to a string.

## Return Values

$result is set to the number of characters in the string. 

$status is not affected. 

## Use

Allowed in all Uniface component types.

## Description

The length statement finds the length of the piece of text in String. The value of $result is set to the number of characters in String. 

If String contains frame marker, ruler, or character attribute characters, they are ignored. 

The length statement is often used to determine where extraction should begin. 

## Example: Find the Length of a String 

The following example finds the length of the string in $1: 

    ; store contents of NOTEPAD in $1
    ; how long is string in $1?
    ; output = 11
    
    $1 = "test string"
    length $1
    $2 = $result
    output = $2

## Example: Finding the Offset to Characters in a String 

The following example uses the length statement to find the offset to the last two characters in the string. In the example, the field INVNUM contains the value 90021387SH. This is the concatenation of a date (13-Feb-1990), a number (87), and a salesman's initials (SH): 

    ; how long is invnum?
    ; $1 contains position second from end
    ; extract last 2 characters
    ; report their total sales
    
    length INVNUM
    $1=$result-1
    $2=INVNUM[$1]
    selectdb (sum(AMOUNT)) %\
       from "INVOICES" %\
       u_where (SALESCODE = $2) %\
       to SALESREPORT.DUMMY

**Related Information**  

[$length](length.md "Return the length of the specified argument.")

[$syntax](syntax.md "Convert a string to a syntax string.")

[$result](result.md "Return the result of certain Proc statements and tree widget events.")