[📋 Table of Contents](../toc.md)

---

# blockdata

Defines a constant block of text. 

BlockName:blockdata Delimiter

... 

... text ... 

... 

Delimiter

## Parameters

  * BlockNamestring identifying the block of text; maximum of 8 characters.

  * Delimitercharacter that indicates the beginning and end of the text block

  * textall lines are considered part of the text until the character Delimiter is encountered.

## Return Values

None

## Use

Allowed in all Uniface component types.

## Description

The blockdata statement is often used to define long sql statements. 

The following rules apply to the use of blockdata: 

  * The blockdata statement must be in the same Proc module (entry, operation, or trigger) as the statement that references the BlockName. 

  * The blockdata statement must be at the end of the Proc module. 

  * More than one blockdata statement is allowed in the Proc module. 

  * In a Proc statement (for example, assignment or putmess), refer to BlockName as $BlockName. 

  * BlockName cannot exceed eight characters in length. 

  * Substituting variables (using two percent signs (%%)) is not possible within text. 

  * The hash character (#) is not allowed as Delimiter. 

## Example: blockdata

The following example shows the use of the blockdata statement to define the text of a letter: 

     ; trigger: Detail
    
    TEXT = $reject
    message "Standard refusal loaded in TEXT field."
    
    reject:blockdata +
    Dear sir,
    
    We regret to inform you that you are in no way suitable
    for the vacancy and that we have hired somebody else. By way of
    consolation, however, we are pleased to inform you that your submission
    has been filed for future reference. Thank you for considering us.
    
    Yours sincerely,+

The following example shows how to use blockdata in operations. The BlockData definition must be in the same Proc module in which it is referenced.

    operation GET_TEXT1
       message/info $Text1

    Text1:blockdata +
    This is Text One+
    ;
    end

    operation GET_TEXT2
       message/info $Text2
    ;
    Text2:blockdata +
    This is text Two+
    ;
    end

**Related Information**  

message

Proc Modules