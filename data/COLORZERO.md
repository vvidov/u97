[📋 Table of Contents](../toc.md)

---

# ColorZero

Enables the use of default system colors as the foreground and background colors for objects on forms.

ColorZero=on | off

Default value:  |  on  
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
Tab and Property in Setup utility:  |  Colors: Widget Color Zero equal to Color=No  
  
## Description

A Uniface object can be assigned to color code No, which means that the object no longer uses Uniface index colors, but is assigned to colors determined by the operating system. 

![Note icon](../images/note_icon.gif)Note: It is recommended that you keep the default value, because setting ColorZero to off causes labels to use index color 0 as the background color, instead of the background color of the parent object. All the labels use this color unless they are explicitly set to another color. 

**Related Information**  

Uniface Index Colors

SystemColors