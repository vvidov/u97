[📋 Table of Contents](../toc.md)

---

# SystemColors

Enables the use of default system colors as the foreground and background colors in forms.

SystemColors=on | off

Default value:  |  on  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Tab and Property in Setup utility:  |  Colors: Use Microsoft Windows color scheme for color NO  
  
## Description

When SystemColors=on, all widgets use the default Microsoft Windows color scheme, unless the widget or label has an explicit color. 

For example, if the Color property of a Label is set to No, the label dynamically uses the color from its parent, changing to match the parent color as necessary. If the label uses an index color, such as 9, the label uses this index color instead of its parent's color.

**Related Information**  

Uniface Index Colors

[ColorZero](COLORZERO.md "Enables the use of default system colors as the foreground and background colors for objects on forms.")