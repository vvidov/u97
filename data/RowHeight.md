[📋 Table of Contents](../toc.md)

---

# Row Height

Height of all rows in a Grid widget. 

Attribute |  Value  
---|---  
Physical Property Name:| rowheight  
Property Type:| string  
Dynamic?:| Yes  
Default Value:| 1 (cell)  
Value |  Description  
---|---  
>= 0|  Number of cells  
>= 0px|  Number of pixels  
  
## Description

The Row Height defines the height of _all_ rows in the Grid widget. To set the row size of the current occurrence, use Current Occurrence Row Size.

When the rowheight property is not set, the height of the rows is determined by the largest font that is used in the row. 

When the rowheight property is set, changing the font of the fields in the grid will not change the height of the rows. 

End users can use the mouse to make a row higher. When you set the rowheight property you will override that. 

## Setting Row Height

  * When the row height is specified in cells, the height is based on the Uniface Font 0, as specified by the Font0 setting in the .ini file.

To specify the row height in cells, you must set an integer for the number of cells. For example: 
        
        $entityproperties(ORDER_LINES)="rowheight=2"

Setting the row height to 0 resets the row height to its initial value. 

  * When the row height is specified in pixels, the minimum height is the height of a cell in Font 0. If you specify a smaller value, it is ignored. 

To specify the row height in pixels, add px after the value. For example: 
        
        $entityproperties(ORDER_LINES)="rowheight=20px"

Setting the row height to 0px resets the row height to its initial value. 

Removing the rowheight property from the property string (as set in the .ini file, or using $entityproperties) resets the height of the rows to the initial height.

Setting the property to an invalid value also resets the row height to the initial value. 

**Related Information**  

[Current Occurrence Row Height](CurrOccRowHeight.md "Set the row height of current occurrence in a Grid widget.")