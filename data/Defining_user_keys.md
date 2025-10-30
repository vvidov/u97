[📋 Table of Contents](../toc.md)

---

#  User Key Definitions

UserKeySequence ^USER_KEY$CharCharacterTerminationCharacter

## Arguments

  * UserKeySequencecharacter sequence that initiates the user key

  * ^USER_KEYidentifies the sequence in the first column as a user key 

  * $CharCharactercharacter to be put in the $char Proc function, making the user key available for use in the User Key trigger. This allows you to distinguish between different user keys. 

  * TerminationCharactercharacter that terminates the user key sequence. All the characters that the user enters between UserKeySequence and TerminationCharacter are put in $result, making them available for use in the User Key trigger.

## Description

When Uniface encounters user key sequences in the event input queue, the User Key trigger (at component level or application level, or both) is activated. The values put in $char and $result can be used in the Proc code in the User Key trigger.

Setting $char makes it possible to define different character sequences for a ^USER_KEY. The character code made available in $char can be used to indicate which character sequence was used to activate the User Key trigger. 

Consider the following definition: 

     ^esc^lL ^USER_KEY^065^009
    ^esc^zZ ^USER_KEY^066^009

In this example: 

  * Escape L and Escape Z are identified as user keys, which activate the structure editor function ^USER_KEY.

  * Escape L puts ^065 in $char. Escape Z puts ^066 in $char. 

  * ^009, the Tab character is the termination character. All the characters that the user enters between the beginning of the user key sequence (Escape L, for example) and the terminator (Tab, for example) are put in $result. 

**Related Information**  

User Key (Component)

User Key (Application)

[$result](result.md "Return the result of certain Proc statements and tree widget events.")

[$char](char.md "In a unifield, return the Uniface character code for the key that activated a trigger.")