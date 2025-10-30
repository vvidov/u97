[📋 Table of Contents](../toc.md)

---

# Bidirectional Character Sets

When using bidirectional character sets such as Arabic and Hebrew, the orientation of writing and displaying characters needs to be considered.

The layout of forms and menus during development is left-to-right, but with the $RTL_APPLICATION setting, it is right-to-left during deployment. This is called _mirroring_. When deployment, a form or menu is a mirror image of what it is during development. Each individual character string and widget appears the same at both development time and deployment time. Only the positions of widgets inside a form and scroll bars are changed to their mirroring positions.

## Forms

The layout direction property can also be specified for an individual form in the Direction window Property. The Direction property overrides the $RTL_APPLICATION setting. A form is mirrored in two ways: 

  * Title bar, vertical and horizontal scroll bar are mirrored.

  * Position of child objects, such as the entities, fields, and widgets painted inside the form is mirrored. 

Figure 1. Form in Development  
![Graphical content.](../images/RTL_Development.jpg)

Figure 2. Deployed Form   
![Graphical content.](../images/RTL_Deployment.jpg)

![Note icon](../images/note_icon.gif)Note: $RTL_APPLICATION has no effect when you test Uniface form inside the Uniface Development Environment. Use /tst on the command line to test the form.

## Menus

In right-to-left mode, the right-to-left order is applied to menu bars, drop-down menus, pop-up menus. All menu items are right-aligned. 

In left-to-right mode, a Help menu, when included, appears in the right-hand corner of a menu bar and the other menus appear on the left side of the bar. However when right-to-left is applied to a menu bar, the Help is not in the left-hand corner. This is a limitation. In right-to-left mode, all menus in the menu bar take their positions one after the other, starting from right-hand corner, and the Help menu appears as the last one (furthest to the left), as seen in the figure:

Figure 3. Menu Bar in RTL Mode  
![Menus in right-to-left mode](../images/PlacementofmenusinmenubarinRTLmodegif.gif)

## Horizontal Scroll Bars

When resizing a component window defined as right-to-left, the horizontal scroll bar is always positioned in the right corner of the window. This ensures that the information in the right corner of the component is always accessible.

## Fields

$RTL_FIELDS=on indicates that the cursor is positioned on the right-hand side of a field and the layout direction of fields is right-to-left during deployment. 

The field layout direction can be changed (overriding the $RTL_FIELDS setting) by setting the Direction property of the field layout. 

The relationship between $RTL_FIELDS, the Direction property, and the layout direction of widgets during development and at deployment is illustrated in the table: 

Table 1. Widget layout direction with the $RTL_FIELDS on and off Setting  |  Development  |  Deployment  
---|---|---  
$RTL_FIELDS = on |  |    
layout direction=Right to Left |  right-to-left  |  right-to-left   
layout direction=Left to Right |  right-to-left  |  left-to-right   
$RTL_FIELDS = off |  |    
layout direction=Right to Left |  left-to-right  |  right-to-left   
layout direction=Left to Right |  left-to-right  |  left-to-right   
  
## Widgets

Command buttons and labels are not affected by layout direction. For a command button, use the Alignment property of Field Layout to set the direction of its text. 

For a label, use the pop-up menu Label  ► Horizontal Alignment to set the layout.

The OCX container widget is always displayed as LTR (Left to Right) regardless the environment and the field layout direction property.

## Editable Widgets and Input Mode

Widgets can be editable or non-editable. Edit box, spin button, and combo box are editable widgets. For editable widgets, apart from the layout directions, the input direction can also be either left-to-right or right-to-left. This is called the input mode. 

There are various combinations of layout direction and input mode direction, such as left-to-right layout and left-to-right input mode, or right-to-left layout and right-to-left input mode and so on. In an editable widget, input mode can also be switched between right-to-left and left-to-right to input bi-directional texts. 

Ensure that the correct IME (Arabic or Hebrew) is installed in the Operating System and check how to switch between input modes. For example, in Windows platform, check this in Regional Options Input > Locales.

## Debug Window

The direction of debug windows is always left-to-right.