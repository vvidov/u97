[📋 Table of Contents](../toc.md)

---

# AutoSizeableColumn

Automatically resize the specified column in the grid when the form is resized. 

Attribute | Value  
---|---  
Physical Property Name| AutoSizeableColumn  
Property Type| numeric  
Dynamic?| No  
Default value| n/a  
  
## Description

This property is applicable only if the grid widget is attached to the right and left borders ([Attach to Window Border](ATTACH_AttachToWindowBorder.md "The Attach to Window Border \(Attach\) widget property attaches the widget \(or area frame\) to one or more form window borders or split bars at runtime. This allows the element to be resized or moved when the window is resized or a split bar moved.")) and the window is resizable (Resizable).

Only one column in a grid widget can be defined as auto-resizable. When the window is resized, this column is resized so that the grid widget adjusts to the new size without no unused column space. 

## Applies to

Grid

## Setting the Property

To set this property: 

  1. In the Define Grid Widget Properties dialog, click More. 

  2. Enter AutoSizeableColumn as the Widget Parameter and a column number as a Value.

To set a default value for this property, set it in the grid widget definition in the .ini file. For example:

    [widgets]
    ...
    Egrid=egrid(font=editfont;labelfont=editfont;autosizeablecolumn=2)

**Applies To**  

Grid