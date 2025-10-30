[📋 Table of Contents](../toc.md)

---

# Menus on Windows CE Devices

Windows CE supports menu bars and pop-up menus. The use of a menu that can be activated by soft keys is encouraged.

Menus on Windows mobile applications have the following characteristics:

  * Menu bars are displayed at the bottom of the screen rather than the top. 

  * If an onscreen keyboard is supported, the menu bar also contains the icon to activate it. 

  * Windows Mobile 5 supports two styles of menu bars: normal menu bars with multiple options, and a soft key menu bar with two options that can be activated by soft keys. 

Old Style Menu Bar |  New Style Menu Bar: Soft Key  
---|---  
![Graphical content.](../images/oldStyleMenu.gif) |  ![Graphical content.](../images/twoItemMenu.gif)  
  
![Tip icon](../images/tip_icon.jpg)Tip: By providing a menu bar, you provide automatic access to the onscreen keyboard. Otherwise, you need to provide another way of bringing up the keyboard. 

## Old Style Menu Bar

A normal menu bar can contain up to 7 options, as long as the text can fit on the screen. If supported, it also contains the icon to control the software input panel (SIP), which is the onscreen keyboard. The right-align marker is ignored.

This type of keyboard is best suited to a PDA, in which a stylus can be used to activate menu options. On telephone devices you would need to program keys to activate the menu.

## Soft Key Menu Bar

A soft key menu bar is available on Windows Mobile 5.0. It is suitable for both telephones and PDAs. Options in the soft key menu bar can be activated by the soft keys under the screen. Since there are only two soft keys, the menu bar contains two items, plus the icon for starting the software input panel (SIP), which is the onscreen keyboard.

Microsoft style guidelines for a soft key menu recommend the left option should perform the action most frequently used or to indicate Done. The right menu option should display a menu that contains all menu options that you would see if it ran on normal Windows. However, Uniface does not enforce these style guidelines, so you are completely free to implement a menu bar as you want. 

A Uniface menu that implements a soft key menu consists of:

  * Cascading menu item referencing a menu for the left button.

  * Right-align marker

  * Cascading menu item referencing a menu for the right button.

**Related Information**  

[Defining Menus for Windows CE Applications](definingMenusForMobile.md "You can implement menus for mobile application just as you do for normal client/server applications.")