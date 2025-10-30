[📋 Table of Contents](../toc.md)

---

# Characters Allowed

Characters that can be used in the field. 

Make your choice for the characters allowed in the field from the following table:

Table 1. Characters Allowed for Field SyntaxCharacters Allowed  | Syntax Shorthand Code | Explanation  
---|---|---  
Digits | DIG | 0-9  
Numbers | NUM | 0-9, . + -  
ASCII | ASC | Unicode range 07F   
Extended ASCII | MUL | Unicode range 0FF  
Full character range (Default) | FUL | Determined by [$FULL_SYNTAX](FULL_SYNTAX.md "Specify the allowed character set for the field syntax definition, when the full character range is specified \(FUL shorthand code\).")  
  
The data type for a field affects what options are available in the Characters Allowed property. Each valid option in the following table is indicated by a bullet (). Each default option is indicated by a double bullet (). 

Table 2. Characters Allowed per Data Type. 

The data type for a field affects what options are available in the Characters Allowed field. Each valid option in the following table is indicated by a bullet (). Each default option is indicated by a double bullet (). 

Characters Allowed  |  Uniface Data Type   
---|---  
S  |  R  |  N  |  F  |  D  |  LD  |  T  |  LT  |  E  |  LE  |  B   
Digits only  |  |  |  |  |  |  |  |  |  |  |   
Numbers only  |  |  |  |  |  |  |  |  |  |  |   
ASCII only  |  |  |  |  |  |  |  |  |  |  |   
Extended ASCII  |  |  |  |  |  |  |  |  |  |  |   
Full character set  |  |  |  |  |  |  |  |  |  |  |    
  
For more information about field syntax shorthand codes, see Field Syntax Shorthand.