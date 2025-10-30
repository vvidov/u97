[📋 Table of Contents](../toc.md)

---

# ColumnWidth

Width of one or more columns in the grid widget.

Attribute |  Value  
---|---  
Physical Property Name:| ColumnWidth  
Property Type:| String  
Dynamic?:| Yes  
Default Value:| N/A  
  
## Value

The value of the ColumnWidth property is an associative list of fields and their sizes, separated by GOLD ; 

ColumnWidth = Field1=Size{; Field2=Size}

  * Fieldliteral name of a field to resize

  * Size positive integer value defining the width of the column. By default, the width is in Uniface character cells, but adding px to the value sets the width in pixels; for example, 100px.

## Applies to

Grid

## Description

The default width of columns is determined by the form layout as designed in the Development Environment. You can change this at runtime if you want to display more of the field contents. Alternatively, you can use the Hover View property of Edit Box and Picture widgets to display the field contents in a tool tip.

If you set the ColumnWidth in Proc, keep in mind that the end user can also change the width of columns by dragging the border of the column, and this always overrides the column width as set in the layout or in Proc. Uniface stores the column width in the registry, so that the form is always restored to the appearance last set by the end user. 

![Note icon](../images/note_icon.gif)Note: The ColumnWidth property is ignored if the AutoSizeableColumn is set for the a specified field.

Use $entityproperties to set (or get) the value of the ColumnWidth property. If you are setting other properties with $entityproperties, and you are setting the width of more than one field, use the subfield separator GOLD ! GOLD ; (!;)to specify the value of ColumnWidth.

When using $entityproperties to set the ColumnWidth in the Exec trigger, follow it with a show statement. (This is not required in other triggers.) 

## Example: Dynamically Set the Column Width

Given that the EMPLOYEE entity is represented as a grid, the following Proc instruction sets the column width of the Name and Birthday columns to 40 and 20 respectively, and attaches the grid to the left border of the window

     $entityproperties(EMPLOYEE) = "ColumnWidth=NAME=50!;Birthday=20";attach=left

## Example: Setting Column Widths in Pixels

The following Proc code sets the column widths of two fields as pixels

     $entityproperties(EMPLOYEE) = "ColumnWidth=NAME=100px!;BIRTHDAY=120px"

**Related Information**  

[AutoSizeableColumn](AutoSizeableColumn.md "Automatically resize the specified column in the grid when the form is resized.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

show