[📋 Table of Contents](../toc.md)

---

# Tab Width

The Tab Width widget property sets all tabs to the specified width, in character cells.

Attribute |  Value  
---|---  
Physical Property Name|  TabWidth  
Property Type|  string  
Dynamic?|  Yes  
Default |  If no value is specified, the width of the tabs is determined by the length of the longest label (including any image defined in the field's ValRep), or the size of the default image (defined with the Default Image)  
Valid Value|  Number, indicating the number of character cells; minimum is 5.  
  
## Description

If set to a valid value, the Tab Width property overrides the Fixed Tab Width property.

If the Tab Orientation is set to Accordion or Stack, the Tab Width is ignored. 

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

**Related Information**  

[Fixed Tab Width](FixedWidth.md "The FixedWidth widget property determines whether the biggest label in tab set defines the tab size used for all tabs, or the tab size varies with its label.")

[Justified](Justify.md "Justifies the tabs so that they occupy the full width of the tab widget.")