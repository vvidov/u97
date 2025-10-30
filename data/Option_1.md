[📋 Table of Contents](../toc.md)

---

# Option

Location for handling the processing that should occur after a menu item is selected. 

Characteristic |  Description  
---|---  
Trigger abbreviation|  OPTN  
Default action|  If no Proc code is present in this trigger, there is no action.   
Return values|  The value of $status has no effect on the structure editor.   
  
## Trigger Activation

The Option trigger is activated whenever a user selects the item from a menu. 

## Description

The Proc code in the Option trigger determines what happens when the menu item is selected. This code operates on the _currently active form_ , even if the menu item belongs to another (inactive) form. As such, the Proc code in an Option trigger can be seen as an extension of the code in the currently active form; Proc functions such as $instancename, $totocc, and so on, return the values for that form. 

Menu items usually define shortcuts; for example, they may be provided to ^RETRIEVE data, to ^STORE data, to ^QUIT a form, or to ^ACCEPT a form. This functionality is usually provided by way of the macro statement. 

![Note icon](../images/note_icon.gif)Note:  You can reference global Procs and variables from the current library in the Option trigger but you cannot directly access local Proc modules. 

## Processing Dynamic Menu Items

Dynamic menus have only one Option trigger, no matter how many menu items they actually contain. The Option trigger must therefore be able to process each menu item in the dynamic menu. To do so, it takes an input parameter of data type String, which contains the identifier of the selected menu item. The following code is typical for the Option trigger of a dynamic menu:

     Params
       String strId : in
    endparams
    
    ;Obtain the id of selected menu item and perform the associated action 
       selectcase strId
           <do action>
       endselectcase

For example, the following code displays a message indicating which menu item has been selected:

     Params
       String strId
    endparams
    
    ;Obtain the id of selected menu item and perform the associated action 
       selectcase strId
           case "MyId1"
                message/info "Option A selected"
           case "MyId2"
                message/info "Option B selected"
       endcase

**Related Information**  

Predisplay

[Defining and Using Menus](Define_a_menu.md "You can define menu bars, context menus, drop-down menus, and dynamic menus for the application as a whole or for individual form components.")