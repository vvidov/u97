[📋 Table of Contents](../toc.md)

---

# Tab Height

The Tab Height widget property defines the height of all tabs in the widget, in character cells. 

Attribute |  Value  
---|---  
Physical Property Name |  TabHeight  
Property Type |  string  
Dynamic? |  Yes  
Default value |  If no value is specified, the height of the tabs is determined by the largest image (if defined). A tab may be represented as an image if Default Image is defined, and/or it may include an image in the label (defined in the widget's ValRep). If the total widget height is smaller than the tab height, the widget height is used.  
Valid Value |  DecimalNumberheight in character cells; can be expressed as a decimal fraction, for example .7  or 2.5.   
  
## Description

Use this property only if the tab height does fit the selected font. 

You can use this property to specify a height that is smaller or larger than the cell height. 

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")