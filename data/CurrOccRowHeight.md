[📋 Table of Contents](../toc.md)

---

# Current Occurrence Row Height

Set the row height of current occurrence in a Grid widget.

Attribute |  Value  
---|---  
Physical Property Name:| CurOccRowHeight  
Property Type:| string  
Dynamic?:| Yes  
Default Value:| 1 (cell)  
Value |  Description  
---|---  
>= 0|  Number of cells  
>= 0px|  Number of pixels  
  
## Description

The Current Occurrence Row Height defines the height of a row when it becomes active. The previous active row gets the initial row height, as defined by the Row Height property, or the default row height.

Setting a different row size for the current occurrence can be useful for displaying data that is too long for one row, or for highlighting the current occurrence.

The initial row height of a grid is based on the largest font used in the row. This may differ from the Uniface Font 0 cell height, as specified by the Font0 setting in the .ini file. You can query the Font 0 cell height using $cellinfo.

  * When the row height is specified in cells, the height is based on the Uniface Font 0, as specified by the Font0 setting in the .ini file.

To specify the row height in cells, you must set an integer for the number of cells. For example: 
        
        $entityproperties(ORDER_LINES)="CurOccRowHeight=3"

Setting the row height to 0 resets the row height to its initial value. 

  * When the row height is specified in pixels, the minimum height is the height of a cell in Font 0. If you specify a smaller value, it is ignored. 

To specify the row height in pixels, add px after the value. For example: 
        
        $entityproperties(ORDER_LINES)="CurOccRowHeight=50px"

Setting the row height to 0px resets the row height to its initial value. 

Removing the property from the property string (as set in the .ini file or using $entityproperties) resets the cells in the grid to the initial grid cell size. 

Setting the property to an invalid value has no effect. 

## Setting Row Height Dynamically

You can set Current Occurrence Row Height dynamically in Proc using the $entityproperties function. For example, the following code sets the row height for the ORDER_LINES entity to 3 character cells. 

     $entityproperties(ORDER_LINES)="CurOccRowHeight=3"

To set the row height in pixels, specify pxafter the value. For example:

     $entityproperties(ORDER_LINES)="CurOccRowHeight=50px"

**Related Information**  

Row Height

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")