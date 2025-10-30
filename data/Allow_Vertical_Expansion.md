[📋 Table of Contents](../toc.md)

---

# AllowVerticalExpansion

Allows the a picture widget to be vertically expanded when it is printed

Attribute | Value  
---|---  
Physical Property Name| AllowVerticalExpansion  
Property Type| boolean  
Dynamic?| Yes  
Default value| False  
  
## Description

This property affects printing only if Preserve Aspect Ratio is selected (True). In this case, allows vertical expansion of the picture widget when it is printed, by the amount required to preserve the image's aspect ratio. 

If set to False, the picture widget maintains its size and the image is sized inside the existing picture widget area. 

To set this property, use More Properties dialog box, available in the picture widget property form. To set it for all picture widgets, add it to the picture widget's definition in the .ini file. 

## Applies To

Picture

**Related Information**  

Preserve Aspect Ratio