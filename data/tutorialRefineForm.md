[📋 Table of Contents](../toc.md)

---

# Refine the User Interface

In this step we improve the layout, and add control buttons to add, save, and retrieve orders

The layout is not very practical, because it shows only a single ORDERLINE with its fields arranged vertically. Although keyboard commands enable you to add and store data, this is not very practical for the user, so we need to add control buttons to perform these functions.

  1. In the Layout Editor of SALES_ORDER, change the layout of the ORDERLINE entity to a row. 

Although you can adjust the size of SALES_ORDER and the sizes and positions of the entities and fields using your mouse, it is easier to re-insert the entity.

     1. Delete the ORDERLINE entity.

     2. Recreate it as a rectangle 80x3 characters.

     3. Load the fieldschoose the Horizontal layout, and change the display widths of the fields to fit width of the ORDERLINE entity.

![Load Fields: ORDERLINE.SALES](../images/loadFieldsORDERLINE2.png)

  2. Move the labels the ORDERLINE entity into the ORDERS entity.

To do so, select each label with `[Ctrl+Click]` and drag it up outside the border of the ORDERLINE entity.

![Note icon](../images/note_icon.gif)Note: Positioning the labels outside the ORDERLINE entity makes it possible to save space when multiple ORDERLINE occurrences are added.

  3. Resize the ORDERLINE entity so it is only one character high.

![SALES_ORDER layout with ORDERLINE as row](../images/loadedORDERLINE3.png)

  4. Draw multiple occurrences of ORDERLINE.

     1. Select the entity ORDERLINE. Notice the square icon in the right lower cornerthe occurrence icon.

     2. Drag this icon down until you have drawn 8 occurrences.

![SALES_ORDER layout with multiple occurrences of ORDERLINE](../images/drawMultiplOccs.png)

![Tip icon](../images/tip_icon.jpg)Tip: Both the ORDERS and ORDERLINE entities are represented using the default entity widget. The only other entity widget is the Grid widget. This would be a suitable alternative for the ORDERLINES entity. For more information, see [Grid](Grid.md "An entity-level widget that represents the fields and occurrences of the entity within a grid framework, resembling a spreadsheet.").

  5. Define a non-modeled component entity to contain control buttons.

     1. Draw another entity on the SALES_ORDER form.

     2. Select this new entity, right-click, and choose Rename. 

     3. Enter `CONTROL` in the Entity Name field and click OK.

![Rename an entity as CONTROL](../images/defineEntityCONTROL.png)

     1. Double-click the CONTROL rectangle to display its properties. 

Notice that the DBMS Path is Not in database. 

![Component Entity Properties for CONTROL entity](../images/entityPropsCONTROL.png)

     2. Close the properties form.

  6. Add a command button to exit the form. 

     1. In the Tool Palette, click the Widget Menu icon  ![Graphical content.](../images/widgetsMenuIcon.png), and choose CommandButton. 

     2. Draw a field inside the CONTROL entity.

     3. Rename the field to `EXIT_BTN`.

     4. Double-click the EXIT Command Button to edit its properties.

     5. Define the Initial Value as `Exit`, set the Characteristics to Control, then click OK.

You can optionally add a Description.

![Component Field Properties for Exit button](../images/controlExitProps.png)

The resulting form looks something like this:

![SALES_ORDER layout with CONTROL entity containing Exit button](../images/controlExitButton.png)

  7. Program the behavior of the Exit button.

     1. In the Structure of the Component Editor, select the EXIT_BTN field.

     2. In the Triggers, select the <Detail> trigger. 

     3. Add the following Proc instructions in the Proc area:
            
            askmess  "Do you want to leave the application?","Yes,No" ; display dialog
            if ($status = 1)    ; if user responds Yes, $status is 1
             exit               ; exit the application
            endif

![Proc code in Detail trigger of EXIT_BTN](../images/controlExitProc.png)

  8. Compile and test the form.

     1. Click Exit in the running form. 

The following dialog should be displayed.

![Askmess Dialog: Do you want to leave the application?](../images/exitDialog.png)

     2. Click Yes to exit.

  9. Define the following additional command buttons in the CONTROL entity.

Table 1. Add Order Button  Name:  |  ADD_ORDER_BTN  
---|---  
Initial Value:  |  Add Order  
Characteristic:  |  Control  
Proc in <Detail> trigger:  | 
         
         creocc "ORDERS", -1 ;create new row for ORDERS  
  
Table 2. Add Line Button  Name:  |  ADD_LINE_BTN  
---|---  
Initial Value:  |  Add Line  
Characteristic:  |  Control  
Proc in <Detail> trigger:  | 
         
         if(ORDERNUM.ORDERS !="")      ; no empty row?
            creocc "ORDERLINE", -1    ; create new row at end
            ORDERNUM.ORDERLINE=ORDERNUM.ORDERS
            call calcTotals           ; calculate totals
         else  
            message/info "You need to create an %\
            order before adding an order line."
         endif  
  
Table 3. Save Button  Name:  |  SAVE_BTN  
---|---  
Initial Value:  |  Save   
Characteristic:  |  Control  
Proc in <Detail> trigger:  | 
         
         macro "^STORE"    ; execute store function  
  
Table 4. Clear Button  Name:  |  CLEAR_BTN  
---|---  
Initial Value:  |  Clear  
Characteristic:  |  Control  
Proc in <Detail> trigger:  | 
         
         clear/e "ORDERS"    ; clear the content  
  
Table 5. Retrieve Button  Name:  |  RETRIEVE_BTN  
---|---  
Initial Value:  |  Retrieve  
Characteristic:  |  Control  
Proc in <Detail> trigger:  | 
         
         retrieve/e "ORDERS"  ;retrieve the ORDER entity
         call calcTotals    ;calculate the totals  
  
  10. Add a form title and change the dimensions of the form.

     1. Choose Go To ► Form Properties from the menu.

     2. In the Title field, add a title, such as `Maintain Orders`.

This title will be displayed in the component instead of SALES_ORDER.

     3. Change the Geometry of the form to better suit the contents. 

For example, change the Depth (that is, the height) to 25. 

![Form properties](../images/formProperties.png)

![Tip icon](../images/tip_icon.jpg)Tip: By default, the form dimensions are locked to 85x35, and will stay this way when the form is run. You must either change the dimensions in the Form Properties, or change the component editor preferences to unlock the component size. Choose Utilities ► Preferences ► Component Editor.

  11. Compile SALES_ORDER and test it.

![Note icon](../images/note_icon.gif)Note: You will get 7 warnings about the assumed maximum length of the new button fields being 40. These are non-database fields, so the length of the field is not important. You can ignore these warnings, or change the Interface property to something like C1.

     1. Click Retrieve to retrieve the data you already created 

     2. Click each command button to see the effects.

Add orders and lines, save the data, clear the form, retrieve the data.

![Enhanced SALES_ORDER form with data](../images/testFormFinal.png)

     3. Exit the form. 

  12. Optionally, choose File ► Create Shortcut to add a shortcut to this form on the Start Page.

  13. Close the Component Editor and return to the Start Page.

**Previous topic:** [Compile and Test the Component](tutorialCompileTestForm.md "In this step, we compile and test the form, creating some orders and their order lines, storing and retrieving the data.")

**Next topic:** [Create a Startup Shell](tutorialCreateAppShell.md "In this step we create a startup shell \(SALES_APP\) that activates SALES_ORDER form.")

**Related Information**  

[Programming in Uniface](programmingInUniface_Intro.md "Uniface provides a great deal of built-in behavior for retrieving, storing, and validating data in an application, making it possible to create a working component in a matter of minutes with no programming at all. However, to provide custom behavior and functionality, you need to use Uniface's Proc language.")