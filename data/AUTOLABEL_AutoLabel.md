[📋 Table of Contents](../toc.md)

---

# Auto Label

The Auto Label widget property determines whether the label for the command button is automatically updated when a new glyph is loaded. 

Attribute |  Value | Description  
---|---|---  
Physical Property Name| AutoLabel|    
Property Type| boolean|    
Dynamic?| Yes|    
Default value| True|    
 | Valid Values|  True | False  
  
## Description

If selected (True), label text is taken from the character mode text for the glyph. The label text is loaded when the glyph is loaded (Default). Associated tool tip text is not displayed, even if the Tool Tip property is set to True. 

If cleared (False), label text is not changed. 

This property only works if the Representation property is set to Uniface.

## Applies To

Command Button

**Related Information**  

Representation