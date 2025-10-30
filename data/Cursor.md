[📋 Table of Contents](../toc.md)

---

# Mouse Pointer

The Mouse Pointer (Cursor) widget property specifies the image to be used on mouse roll-over.

Attribute |  Value  
---|---  
Physical Property Name| Cursor  
Property Type| string  
Dynamic?| Yes  
Default value| Depends on widget  
Physical cursor name |  Representation |  Description  
---|---|---  
UAppStarting|  ![Graphical content.](../images/Wait_i.gif)|  Standard arrow and small hourglass  
UArrow|  ![Graphical content.](../images/Arrow_I.gif)|  Standard arrow  
UCrosshair|  ![Graphical content.](../images/Cross_I.gif)|  Crosshair  
UHand|  ![Graphical content.](../images/Hand_I.gif)|  Hand  
UHelp|  ![Graphical content.](../images/Help_I.gif)|  Arrow and question mark  
UIBeam|  ![Graphical content.](../images/Beam_I.gif)|  I-beam  
UNo|  ![Graphical content.](../images/No_I.gif)|  Slashed circle  
USizeAll|  ![Graphical content.](../images/Move_I.gif)|  Four-pointed arrow pointing north, south, east, and west  
USizeNESW|  ![Graphical content.](../images/Size1_I.gif)|  Double-pointed arrow pointing northeast and southwest  
USizeNS|  ![Graphical content.](../images/Size4_I.gif)|  Double-pointed arrow pointing north and south  
USizeNWSE|  ![Graphical content.](../images/Size2_I.gif)|  Double-pointed arrow pointing northwest and southeast  
USizeWE|  ![Graphical content.](../images/Size3_I.gif)|  Double-pointed arrow pointing west and east  
UUpArrow|  ![Graphical content.](../images/Up_I.gif)|  Vertical arrow  
UWait|  ![Graphical content.](../images/Busy_I.gif)|  Hourglass  
  
## Description

Specifies the system cursor image to be used on mouse roll-over, that is, when the mouse pointer is positioned over the widget. 

## Setting in Proc

You can set the value of the Cursor property in Proc using the $properties or $fieldproperties functions, for example:

     $fieldproperties(EDITFIELD)="cursor=uarrow"

If you set the Cursor property with $properties, every occurrence of the field shows the same cursor. If you set it with $fieldproperties, the cursor is shown only on the field in the current occurrence. 

To ensure that the desired occurrence is the current one, use setocc prior to $fieldproperties, for example during initialization (when retrieving data) or when the user performs an action (such as clicking a button). setocc does not switch the focus, so no triggers are fired, which could interfere with displaying mouse cursors.

## Applies To

  * [Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")

  * [Color Box](ColorBox.md "The color box widget enables you to enter a color as a color name or RGB value.")

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")

  * Drop-Down List

  * Edit Box

  * Picture

  * Spin Button