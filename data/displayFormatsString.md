[📋 Table of Contents](../toc.md)

---

# Display Formats for Strings

When defining the layout of fields with data type String, it is possible, although not usual, to apply a display format.

The display formats for fields with data type String are limited because string data is normally expected to be displayed in it's entirety. If more extensive formatting is required, use string manipulation and substitution functions to assemble the string, and then assign it to a field.

Table 1. Display Formats for Fields with Data Type String Display Format  | Meaning | Shorthand Code | Input | Result  
---|---|---|---|---  
?  | Display a character from data element.  | DIS(??????) | Plato | Plato  
|  |  | Socrates | Socrat  
Any ASCII character  |  That ASCII character as a constant; can only be used in combination with another string display format  | DIS(Mr. ??????) | Plato | Mr. Plato  
|  |  | Socrates | Mr. Socrat  
%?  | Display a question mark.  | DIS(Mr. ?????%?) | Plato | Mr. Plato?  
|  |  | Socrates | Mr. Socra?  
%%  | Display a percent symbol.  | DIS(???%%) | 100 | 100%  
|  |  | 80 | 80  

**Related Information**  

Substitution in String Values

Extracting Values From String Data