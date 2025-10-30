[📋 Table of Contents](../toc.md)

---

# Defining Dynamic Menus

You can dynamically control the content of a drop-down or pop-up menus using Proc code. First define a menu containing a menu item of type Dynamic Menu, then build the dynamic menu in the Predisplay trigger, and handle the use selection of an item in the Option trigger. 

  1. Choose Editors ► Library ► Menu. Select or create the menu that will contain the dynamic menu.

  2. Insert a menu item of type Dynamic Menu at the desired location in the menu. 

This acts as a placeholder for the dynamic menu and provides a location for the Proc code required to generate the menu options and program their behavior. 

  3. Edit the Predisplay trigger of the dynamic menu placeholder.

Generate a nested associative list with the contents of the dynamic menu and insert it using the $inlinemenu Proc function. 

For example:

![Callout number 1](../images/zzCallout1.png)|  Define the first menu item by building a list of properties. For the supported properties, see [$inlinemenu](inlinemenu.md "Insert or retrieve one or more menu items at the location of a dynamic menu placeholder").  
---|---  
![Callout number 2](../images/zzCallout2.png)|  Add the menu item to the list of options for the dynamic menu. Each menu option must have an identifier, which can be used in the Option trigger to define its behavior. In this case, it is A.  
![Callout number 3](../images/zzCallout3.png)|  Build a list of properties for the second menu item.  
![Callout number 4](../images/zzCallout4.png)|  Add the second item to the list of options for the dynamic menu as B.   
           
         ; Predisplay trigger of dynamic menu placeholder
         variables
           string vMenuItem
         endvariables
         
         ;Define a dynamic menu item               ![Reference to callout number 1](../images/zzCallout1.png)
         putitem/id vMenuItem, "TYPE", "Option"
         putitem/id vMenuItem, "TEXT", "Option % A"
         putitem/id vMenuItem, "IMAGE","@ball.png"
         
         ; Add it to the dynamic menu 
         putitem/id $inlinemenu, "A", vMenuItem    ![Reference to callout number 2](../images/zzCallout2.png)
         
         ; Define another menu item                ![Reference to callout number 3](../images/zzCallout3.png)
         putitem/id vMenuItem, "TYPE", "Option"
         putitem/id vMenuItem, "TEXT", "Option B"
         putitem/id vMenuItem, "CHECKED", "T"
         
         ; Add it to the dynamic menu 
         putitem/id $inlinemenu, "B", vMenuItem    ![Reference to callout number 4](../images/zzCallout4.png)

  4. Edit the Option trigger of the dynamic menu placeholder. 

Add Proc code to determine which menu item was selected by the user and to perform the corresponding action.

For example, the following code displays a message indicating which menu item has been selected:
         
         ;Option trigger
         ;Input parameter contains the identifier of the selected menu item
         params
            string strId : IN
         endparams
         
         ;Obtain the id of selected menu item and perform the associated action 
         selectcase strId
            case "A"
                 message/info "Option A selected"
            case "B"
                 message/info "Option B selected"
         endselectcase

  5. Compile the menu.

**Related Information**  

Dynamic Menu Items

[Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")

[$inlinemenu](inlinemenu.md "Insert or retrieve one or more menu items at the location of a dynamic menu placeholder")