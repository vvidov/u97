[📋 Table of Contents](../toc.md)

---

# Labels

Labels for columns that appear in the Details List View of the tree widget

Attribute | Value  
---|---  
Physical Property Name| Labels  
Property Type| single-line string  
Dynamic?| Yes  
Default value|   
  
## Description

This property consists of a GOLD ! separated string containing labels for columns that appear in the list view that has the List View Style set to Details. These are initially defined in the Define Columns of List View dialog box when defining a tree widget for a field. 

Use this property to change the labels for the columns of the list view.

If a label exceeds the size of its column, the label is truncated. Use the Column Width field ([Formats](FORMATS.md "Collection of properties defining the appearance of columns in the Details style of the list view of the tree widget.") property) to specify the size for each column.

## Syntax

labels = ColumnLabel1 {!ColumnLabel2 ! ... { ! ColumnLabeln } } 

## Arguments

ColumnLabel is any ASCII string. 

## Applies To

Tree