[📋 Table of Contents](../toc.md)

---

# Type

Determines the role of tree items, and specifies the icons that are used to represent these tree items at run time. 

Attribute |  Value  
---|---  
Physical Property Name| TYPE  
Property Type| string  
Dynamic?| Yes  
Default value| N/A  
  
## Description

The Type property is a Gold-separated string defining the name and properties of a tree item type. It has the following syntax:

Type ; Node ; StateIcons

  * Typespecifies the name of the tree item type in the following format: 

TYPEN = TypeName

    * TypeNameany string that does not contain subfield separators

    * Ninteger that is incremented sequentially for each unique occurrence of item type

  * Nodeindicates whether the tree item is a node or leaf. 

NODEN = T | F

If NODEn=T, the tree item is a node. If NODEn=F, the tree item is a leaf 

  * StateIconsspecifies the icon to use when the tree item has a specific state; consists of a GOLD ; separated list containing the state value and icon name, as follows:

NORMALN = ImageName ;  SELECTEDN = ImageName ;  OPENIDN = ImageName ;  OPENSELECTN = ImageName

    * Normalspecifies the image to use when the item is not open and not selected; mandatory.

    * Selectedspecifies the image to use when the item is selected in the List View (if specified). 

    * Openspecifies the image to use when the item is open in the Tree View, but not selected; valid only Node=T. 

    * OpenSelectspecifies the image to use when the item; valid only Node=T. 

    * ImageNamename of a bitmap or glyph.

## State Icons

For best results follow the convention used in Microsoft Windows Explorer, which uses the same icon for Normal and Selected (a closed folder, for example) and another icon for Open and OpenSelect (an open folder, for example).

The width, height, and color-depth of all icons are determined by the image specified in the widgets NORMAL1 property value. Any other icon that does not conform to these three values is discarded and will not be used in the widget. 

If no other icons are specified, the icon for Normal state is used. If an icon is specified for Normal and for Selected, but not for Open, the Select icon is used.

When using PNG files as icons, image transparency is not supported. 

## Applies To

[Tree](Tree.md "A hierarchical representation of data used for navigating through structured data.")

     $1 = "TYPE1=ORGANIZATION;NODE1=T;NORMAL1=^I_NORMAL;OPEN1=^OPEN"
    $2 = "TYPE2=DEPARTMENT;NODE2=F;NORMAL2=^I_FILNORMAL;SELECTED2=^I_FILSELECT"
    $properties(TREFLD) = "%%$1%%%;%%$2"