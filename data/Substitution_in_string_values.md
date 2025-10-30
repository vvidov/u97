[📋 Table of Contents](../toc.md)

---

# Substitution in String Values

When creating a string constant, it is often useful to substitute the current value of a field, variable, or function. This is done by using two percent signs (%%) followed immediately by the name of the field, variable, or function. 

For example: 

    message "FIELDA contains %%FIELDA; variable $1 is %%$1"

If FIELDA contains AAAA and $1 contains 1111, the following message appears: 

    FIELDA contains AAAA; variable $1 is 1111

Substitution is possible in any constant string parameter, except in the perform and blockdata statements. Substitution is often used in statements that display text (message. askmess, and so on), in assignment statements, and in global messages and help texts. 

## Rules for String Substitution

The following rules apply: 

  * Two percent signs (%%) followed by the name of a field, variable, or function is replaced by the current value of that field, variable, or function. 

  * Only one level of substitution is done; that is, if the current value of the field, variable, or function being inserted contains an indication of further substitution, that indication is ignored. 

  * To prevent ambiguity in interpreting a field, variable, or function name in a string, follow the name with three percent signs (%%%). For example: 
        
        message "%%$$GLOBVAR%%%XYZ"

  * In situations where trailing spaces are ordinarily removed, use three percent signs (%%%) following the trailing spaces to ensure that the trailing spaces are not removed when the text is stored or interpreted. This can be useful for defining such things as global messages or list items that contain trailing blanks. 

  * A space following two percent signs is automatically removed by the Proc compiler; the two percent signs appear unchanged. 

  * Use two percent signs followed by a double quotation mark (%%") to include a double quotation mark in the resulting string. 

  * Use two percent signs followed by a left or right angle bracket (%%< or %%>) to include the angle bracket in the resulting string. 

  * Use two percent signs followed by a caret (%%^) to include a carriage return in the resulting string. 

  * To use an operator (such as -> or {} or any other operator) in string substitution, enclose the whole expression in parentheses.

Table 1. Examples of String Substitution Example  |  Result   
---|---  
; the current entity is ENT1 ; global constant OK is 0 |    
; initialize values  $1 = 1111 $$GVAR1 = 999 FIELDA.ENT1 = "AAAA"  |  Values are initialized.   
"Values %%FIELDA %%$1 %%$entname" "FIELDA contains %%FIELDA." "FIELDA contains %%FIELDA%%%." "FIELDA contains %%"%%FIELDA%%"" | Values AAAA 1111 ENT1 FIELDA contains AAAA FIELDA contains AAAA. FIELDA contains "AAAA"  
"%%FIELDA.001" "%%FIELDA%%%.001" "%%$1%%%001" "%%$$GVAR1%%%xyz" |  Compile error: 1000 - Field FIELDA.001 not found.  AAAA.001 1111001 999xyz  
"%%$USER" "%% $USER" "%%  $USER" "% % $USER" | KAYE %%$USER %% $USER % % $USER  
"Roses are red%%^Violets are blue" | Roses are red Violets are blue  
$2 = "%% FIELDA" "%%$2" | %%FIELDA  
"%%<OK%%> is <OK>" | <OK> is 0  
"%%(vFieldA->$parent->$parent)%%%" | ENT1  
"%%(1+2)" | 3  

**Related Information**  

[String Constants](String_constants_5C8EF90ED557CACD95016D037EA7F484.html "A string constant is enclosed in double quotation marks \("\). Any ASCII character is a valid character in a constant string. A block of text defined with the blockdata instruction can also be a string constant.")

[Operators](Operators.md "Operators perform arithmetic, relational, logical, string manipulation, struct member dereference, operation dereference, and field indirection operations in Proc instructions.")