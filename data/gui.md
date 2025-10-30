[📋 Table of Contents](../toc.md)

---

# $GUI

Select the GUI driver to use. 

$GUI {=} GUIpath | GUIpath

## Arguments

  * GUIpathpath to the GUIdriver, preceded by a dollar symbol ($); one of: $MSW for Windows or $CHR for character mode.

  * GUIdriverthree-letter mnemonic for the GUI driver, followed by a colon (:). 

## Defaults

Assignment file: |  client assignment files   
---|---  
Section: |  [SETTINGS]  
Default value: |  None  
  
## Description

The $GUI setting determines whether the application runs in character mode or with a Windows graphical user interface, for this application session.

Setting $GUI overrides the GUI driver selected during installation. 

![Note icon](../images/note_icon.gif)Note: You cannot use $GUI to set the mode of Microsoft Windows (for example, classic) under which the Uniface application is running. You can use $oprsys to determine the operating system mnemonic.

You can use the Proc function $gui to test for the GUI driver in use. 

## Character Mode

In character mode, proportional font spacing and pixel-based screen painting are not possible. Some types of widget are unsupported, in which case they are displayed as unifields. 

The path to the character mode driver is $CHR. If, for example, you want to run an application in character mode, while the default GUI driver selected at installation time was $MSW, you could use the following assignment: 

     $GUI = $CHR

The GUIdriver you specify must be linked with the application. The character mode driver ($CHR) is always available, along with the default GUI driver selected at installation time. 

**Related Information**  

[$gui](gui.md "Return the mnemonic for the user interface.")

[$oprsys](oprsys.md "Return a mnemonic for the operating system used by Uniface.")

[Controlling the Appearance of an Application](ApplicationAppearance.md "For most users, the user experience is dominated by the user interface and the ease with which they can accomplish their tasks. The application appearance includes the colors, images, widgets, and fonts. The ease of use is determined by the application design as a whole, the controls, navigation, menus, toolbars, and messages, and the sequencing of forms and events.")