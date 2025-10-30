[📋 Table of Contents](../toc.md)

---

# Defining Menus for Windows CE Applications

You can implement menus for mobile application just as you do for normal client/server applications. 

On Windows CE, Microsoft recommends implementing a menu bar that can be activated by soft keys. The left option should perform the action most frequently used, or to indicate Done. The right menu option should display a menu that contains all menu options that you would see if it ran on normal Windows. However, these are just guidelines, so you are completely free to implement a menu bar as you want. 

  1. To define a soft key menu bar:

     1. Create a drop-down menu for the left button.

If you want the left menu option to perform an action rather than display a menu, define only a separator in this menu and program the action in its Predisplay trigger. When testing this on normal Windows platforms, the separator is displayed. However, on Windows Mobile, it is not.

     2. Create drop-down menu for the right button.

The maximum number of options depends on the platform. For example, 11 item for the Pocket PC, or 9 for a Smartphone.

     3. Define a menu bar containing the following: 

        * Cascading menu item referencing the menu for the left button.

        * Right-align marker

        * Cascading menu referencing the menu for the right button.

Figure 1. Soft Key Menu Definition  
![Graphical content.](../images/twoButtonMenuDef.gif)

This construction result in a menu bar that looks like this:

![Graphical content.](../images/twoItemMenu.gif)

  2. To implement a normal menu bar:

     1. Define the drop-down menus that the menu bar needs to reference.

     2. Define a menu bar with a maximum of 7 items.

**Related Information**  

Menus on Windows CE Devices