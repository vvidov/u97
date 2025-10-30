[📋 Table of Contents](../toc.md)

---

# Formats

Collection of properties defining the appearance of columns in the Details style of the list view of the tree widget.

Attribute |  Value  
---|---  
Physical Property Name| Formats  
Property Type| string  
Dynamic?| Yes  
Default value|   
  
## Description

The Formats property for the tree widget combines some of the properties represented in the Define Columns of List View dialog box. This property formats the appearance of columns in the Details style of the list view of the tree widget (when the List View Style is R). 

Use this property to dynamically specify the sort order, alignment, and width of a column. Separate items in the string using GOLD ! (!).

## Synopsis

formats = ColumnFormat1 {!ColumnFormat 2{!...ColumnFormatn}}

where:

ColumnFormat is SortValue{Alignment{ColumnWidth}}

## Arguments

  * SortValuesort order of the column; For more information, see Sorting.)

  * Alignmentalignment of column's label text; values can be L (Left), R (Right), or C (Center).

  * ColumnWidthwidth, in character cells, of the selected column. Value must be an integer greater than or equal to 0. If omitted, the width is unchanged. If zero, the width is determined by the width of the column label. 

The following example formats the first three columns of the List View of the tree TREEFLD as follows:

  * Sort data in the first column alphabetically, aligned left, width 30 characters.

  * Sort data in the second column numerically, aligned right, width 10 characters.

  * Sort data in the third column by tree item type, leaving all other format settings unchanged.

    $properties(TREEFLD) = "formats=CL30!NR10!I"

**Applies To**  

Tree