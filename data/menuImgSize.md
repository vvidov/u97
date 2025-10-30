[📋 Table of Contents](../toc.md)

---

# Image Size

Defines the size used to display an image in widgets and menu items, when both an image and text are defined for the value. 

Attribute  |  Value   
---|---  
Physical Property Name  |  ImgSize  
Property Name |  TabEx and Command Button: Label Image Size Drop-down List and Listbox: Item Image Size  
Property Type  |  String   
Dynamic?  |  No  
Default  |  IMG_SMALL  
Valid Values  |  IMG_SMALL | IMG_MEDIUM | IMG_LARGE | IMG_XLARGE | IMG_NONE | IMG_HUGE  
Value  |  Size in Pixels   
---|---  
IMG_SMALL |  16 x 16  
IMG_MEDIUM |  20 x 20  
IMG_LARGE |  24 x 24  
IMG_XLARGE |  32 x 32   
IMG_HUGE |  128x128 (Command Button only)  
IMG_NONE |  0; suppresses display of the image  
  
## Applies To

  * [Command Button](Command_button.md "The command button widget is a control that activates the Detail trigger of the associated field, usually when the user clicks the button with the mouse cursor.")
  * [Drop-Down List](Drop_down_list.md "The drop-down list widget allows the user to select one value from a list of alternative choices.")
  * [List Box](List_box.md "The list box widget represents a field as a permanently open list of possible values, of which one or more can be selected.")
  * TabEx
  * Menu Objects

## Description

Menu items and some widgets can include both an icon and text in the value. The default icon size is 16x16 pixels, but this can increased to as much as double the size. 

To change the value in Proc, use $fieldproperties. For example:

     $fieldproperties(SaveBtn) = "imgsize=IMG_MEDIUM" 

Figure 1. Result  
![Command Button with medium imag and text](../images/ButtonWithImageAndText.png)

## Command Button

For command buttons, this property is supported only when the Representation property is set to Uniface.

The size of the widget itself cannot be changed dynamically. If you change the ImgSize or ImageLabelAlign properties in Proc, ensure that the command button dimensions are large enough for the image and the text to fit.

## Drop-Down List and List Box

In list box and drop-down list widgets, changing the ImgSize changes the amount of space allocated for each item in the ValRep. 

IMG_SMALL |  IMG_LARGE  
---|---  
![Small images in drop-down widget](../images/ValRepWithImages.png)|  ![Large images in drop-down list widget](../images/ValRepWithLargeImages.png)  
  
## Menus

For menus, the ImgSize property can only be set globally for all menus

Uniface always reserves an area in front of a menu item for an image. This ensures that some menu items have an image defined and others do not, the text of all menu items is correctly aligned. Changing the size of images in menus also changes the amount of space reserved.

## Example: Setting Image Size for Menus

Assume that some of the File menu items have icons. For example. the Open item is defined as : "@open.png!Open". In the usys.ini file, the following properties defined for menus:

     [application]
    menu=umenu(backcolor=#fdfdfd;forecolor=black;backcolorselect=#c0ddfc)

The default image size is IMG_SMALL, which looks like this: 

![Default image size in menus](../images/enhancedmenu3.png)

If the image size is change to IMG_XLARGE, the images are enlarged.

     [application]
    menu=umenu(ImgSize=IMG_XLARGE;backcolor=#fdfdfd;forecolor=black;backcolorselect=#c0ddfc)

Figure 2. Extra Large Image Size  
![Medium image size in menus](../images/enhancedmenu2.png)

**Related Information**  

Representation