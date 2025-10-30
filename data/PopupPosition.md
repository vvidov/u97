[📋 Table of Contents](../toc.md)

---

# Position

Defines the position of a popup window, relative to its anchor field or to a popup rectangle defined for the field.

Attribute  |  Value   
---|---  
Physical Property Name  |  position  
Property Type  |  String   
Dynamic?  |  No  
Default  |  BOTTOMLEFT_DOWNRIGHT  
  
Table 1. Values. 

The values are expressed in the format Corner_Direction, where:

  * Corner is the corner of the field or popup rectangle that serves as the point of origin for the popup window
  * Direction is the vertical and horizontal direction.

The popup window cannot overlay the field (unless a popup rectangle is defined within the field), or the popup rectangle itself.

Value (Corner_Direction) |  Description  |  Display  
---|---|---  
BOTTOMLEFT_DOWNRIGHT |  Window starts from the bottom left corner of the field or rectangle, and drops down to the right.  |  ![Window starts from the bottom left corner of the field or rectangle, and drops down to the right.](../images/leftBottom_Down.png)  
BOTTOMLEFT_UPLEFT |  Window starts from the bottom left corner of the field or rectangle, and pops up to the left. |  ![Window starts from the bottom left corner of the field or rectangle, and pops up to the left.](../images/leftBottom_up.png)  
BOTTOMRIGHT_DOWNLEFT |  Window starts from the bottom right corner of the field or rectangle, and drops down to the right.  |  ![Window starts from the bottom right corner of the field or rectangle, and drops down to the right.](../images/rightBottom_Down.png)  
BOTTOMRIGHT_UPRIGHT |  Window starts from the bottom right corner of the field or rectangle, and pops up to the right |  ![Window starts from the bottom right corner of the field or rectangle, and pops up to the right](../images/rightBottom_up.png)  
TOPLEFT_DOWNLEFT |  Window starts from the top left corner of the field or rectangle, and drops down to the left.  |  ![Window starts from the top left corner of the field or rectangle, and drops down to the left.](../images/leftTop_Down.png)  
TOPLEFT_UPRIGHT |  Window starts from the top left corner of the field or rectangle, and pops up to the right. |  ![Window starts from the top left corner of the field or rectangle, and pops up to the right.](../images/leftTop_Up.png)  
TOPRIGHT_DOWNRIGHT  |  Window starts from the top right corner of the field or rectangle, and drops down to the right.  |  ![Window starts from the top right corner of the field or rectangle, and drops down to the right.](../images/rightTop_Down.png)  
TOPRIGHT_UPLEFT |  Window starts from the top right corner of the field or rectangle, and pops up to the left. |  ![Window starts from the top right corner of the field or rectangle, and pops up to the left.](../images/rightTop_Up.png)  
  
## Description

If the field or rectangle is located too close to the edge of the screen to correctly display the popup window at the specified position, the position is automatically reversed. For example, BOTTOMLEFT_DOWNRIGHT becomes TOPRIGHT_UPLEFT. 

If the PopupRect widget property has been used to define a rectangle that is outside the screen boundaries, the popup window is displayed in the center of the screen. For more information, see PopupRect.

![Note icon](../images/note_icon.gif)Note: You should not try to control the size or position of the popup window using $windowproperties. This can lead to unexpected results because the starting point for the size properties is the upper left corner of the window, while the starting point for the popup window is relative to the field or popup rectangle, and the corner specified with the position property .

## Example: Activating a Popup Form

The following example activates a component instance (ClientDetails) of the form (CLIENT_DETAILS_FRM) as a popup window. The windowtype and position properties are provided as a string.

     ; Detail trigger of CLIENT field
    newinstance "CLIENT_DETAILS_FRM","ClientDetails","windowtype=popup;position=TOPRIGHT_DOWNRIGHT"
    activate "ClientDetails"

## Applies To

Popup Window

**Related Information**  

Popup Window

[$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")