[📋 Table of Contents](../toc.md)

---

# Create a Library and Menus

In this step, we will create a menu bar with three drop-down menus (File, Edit, and Help). Menus, like other global objects, are stored in a library, which we need to define first.

Create a library (SALES_LIB) with a menu bar (SALES_MB) that consists of three drop-down menus (File, Edit, and Help). Each drop-down menu consists of some menu items, for example, Help and About for the Help drop-down menu.

  1. Create a library for the Sales application called SALES_LIB.

     1. From the Start Page, choose Editor ► Library ► Properties.

     2. Click New. 

     3. Enter `SALES_LIB` in the Library Name field, and click OK.

  2. Create a menu bar called SALES_MB.

     1. Choose Editor ► Library ► Menus.

     2. Select SALES_LIB in the list of libraries.

     3. Select the Menu Bar icon.  ![Menu Bar icon](../images/icMenuBar.png)

     4. Enter the menu bar name, language and description. 

        * Menu field: `SALES_MB`
        * Language: `USA`
        * Description: `Menu bar for Sales App`

![Create menu bar called SALES_LIB](../images/createMenuBar1.png)

     5. click OK.

A dialog box appears with the message Specified Menu SALES_MB does not exist. Create new Menu?.

     6. Click Yes.

  3. Define the items in the menu bar.

     1. In the Menu Editor (Define Menu), enter `File` in the Item field.

     2. Click the Referenced Menu field in the Details section.

The value of the Item field is used as the name of the referenced menu. If there is no menu of that name (which is the case here), a drop-down menu of that name is created.

     3. Create two more drop-down menus: `EDIT` and `HELP`.

![Menu Editor showing SALES_MB menu bar definition](../images/createMenuBarItems.png)

  4. Save the menu bar. Press `[Ctrl+s]` or choose File ► Save.

  5. Define the File menu.

     1. Select File in the Item field and click Open.

     2. Create two Options items: Save and Exit.

![Menu Editor width File menu definition](../images/defineFileMenu.png)

     3. Click Triggers to code the behavior of the Save and Exit options.

     4. In the Structure window, select Save and, in the Triggers pane, select Option. Enter the following Proc code in the Proc code area:
            
            macro "^STORE"

![Trigger Editor showing Option trigger for Save Option](../images/programSaveOption.png)

     5. Enter the following code in the Option trigger for the Exit option:
            
            exit

     6. Save the menu and close the Trigger Editor.

  6. Define the Edit menu.

     1. In the Menu Path field, select SALES_MB. 

     2. In the Item field, double-click Edit.

     3. Create two Option items, Clear and Retrieve.

     4. Click Triggers, and enter Proc code in theOption triggers of the EDIT menu items:

Menu name |  Proc code  
---|---  
Clear | 
            
            clear/e "ORDERS.SALES"  
  
Retrieve | 
            
            retrieve/e "ORDERS.SALES"  
  
     5. Save the menu and close the Trigger Editor.

  7. Define the Help menu.

     1. In the Menu Path field, select SALES_MB, and double-click Help. 

     2. Create Option items Help and About.

     3. Click Triggers, and enter Proc code in the Option triggers of the HELP menu items:

Menu name |  Proc code  
---|---  
Help | 
            
            help/topic,  "sales_help"  
  
About | 
            
            activate "SALES_ABOUT"  
  
     4. Save the menu and close the Trigger Editor.

  8. Select SALES_MB again, then choose File ► Compile to compile the menu bar and its three drop-down menus. 

The Message Line should show No compilation messages in 4 menu(s).

  9. Optionally, choose File ► Create Shortcut to add a shortcut to this menu on the Start Page.

  10. Click OK  to close the Menu Editor and return to the Start Page.

**Next topic:** Create a Help File and SALES_ABOUT Form

**Related Information**  

[Menus and Toolbars](MenusAndToolbars.md "Menus and toolbars are organized groups of items that enable users to see and execute application commands.")

[Defining Libraries and Global Objects](defingingLibrariesAndGlobalObjects_Intro.md "Libraries are collections of objects that can be reused by other application components. Libraries can include language definitions, counters, and global objects such as menus and tool bars, messages, global variables and constants, images, and so on.")

[Programming in Uniface](programmingInUniface_Intro.md "Uniface provides a great deal of built-in behavior for retrieving, storing, and validating data in an application, making it possible to create a working component in a matter of minutes with no programming at all. However, to provide custom behavior and functionality, you need to use Uniface's Proc language.")