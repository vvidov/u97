[📋 Table of Contents](../toc.md)

---

# Mapping

Specify how the data is extracted from the source field and copied to the target field. 

Data is mapped when the criteria in the Use Mapping condition is met. When you choose a mapping option, an explanation of the mapping is displayed in the field directly below.

Use the skip options to specify whether to skip character, and if so, how many.

  * No Skipdo not skip any characters before copying. 

  * Skipskip a number of characters in the source field before copying. Enter the number of characters in the adjacent field. 

Use the copy options to specify how you want the data to be copied (after skipping the required number of characters). 

  * Copy Allcopy all remaining data. 

  * Copycopy a specific number of characters. Enter the number of characters in the adjacent field. 

  * Copy Fromcopy the data beginning with a specific character. Enter the character in the adjacent field. 

  * Copy Up Tocopy data up to a specific character. Enter the character in the adjacent field. 

The skip and copy options combine to provide the complete mapping: 

Table 1. Field Mapping OptionsOptions |  No Skip |  Skip  
---|---|---  
Copy All  |  Copy the source field to the target field.  |  Skip the specified number of characters of the source field, then copy the remaining characters.   
Copy | Copy the first n characters of the source field, where n is a number, .  |  Skip the specified number of characters of the source field, then copy n characters.  
Copy From  | Copy all characters after the first specified ASCII character.  |  Skip the specified number of characters characters of the source field, then copy characters from the next x.   
Copy Up To  |  Copy characters up to the first specified ASCII character.  |  Skip the specified number of characters characters of the source field, then copy characters up to the next x.   
  
**Related Information**  

Use Mapping