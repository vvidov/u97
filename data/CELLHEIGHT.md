[📋 Table of Contents](../toc.md)

---

# CellHeight

Specifies the cell height (as a percentage of the cell height of Font 0) used to display widgets.

CellHeight=Percentage

## Arguments

Percentageallowed values are from 100 through 200.

Default value:  |  100, that is, use the same cell height as Font 0.   
---|---  
File section:  |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Description

When the cell height is defined as 100, the widget frame is drawn outside the area of an edit box. As a result, different widget types may appear to be unevenly aligned. If you increase CellHeight, for example to 110, the widget frames are drawn inside all widgets, ensuring that the widgets are evenly aligned, vertically.