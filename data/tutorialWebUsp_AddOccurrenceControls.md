[📋 Table of Contents](../toc.md)

---

# Add Order Lines and Occurrence Controls

In this step, we add the ORDERLINE entity to the SALESS_ORDER component, and control buttons that enable you to add and delete order lines and orders.

An order should contain order lines, and it must be possible to add multiple order lines. To do this, you need to add the ORDERLINE entity to the static server page, and add another button, which will add lines to each order. Unlike the entity control buttons, which operate outside the occurrence, this button works within the occurrence context.

  1. In the SALESS_ORDER component, add the ORDERLINE entity to the component structure.

     1. In the Component Structure, select the TOTAL field of entity ORDERS.SALES.

     2. From the context menu, choose Insert Entity ► After.

A new entity is inserted after the last field, as a child of ORDERS.SALES.

     3. Select the newly-created entity and from the context menu, select Rename. 

     4. In the Rename dialog, set the Type to Down. 

This instructs the dialog to only show down entities (also known as many entities) of the outer entity ORDERS.SALES. Only one down-entity is available for ORDERS.SALES, which is ORDERLINE.SALES.

![Rename Entity form, showing down entity \(ORDERLINE\) of ORDER](../images/renameOrderline.png)
     5. Select ORDERLINE and click OK.

     6. With ORDERLINE selected, select Edit ► Load Fields.

     7. In the Load Fields dialog, select all fields except for ORDERNUM.

This is the foreign key to the ORDER entity and always contains the same value as field ORDERNUM of entity ORDERS.SALES. 

![Load Fields form for ORDERLINE](../images/loadFieldsORDERLINE1.png)

     8. Make sure Include Labels is checked and click OK. 

In the Component Structure, the order of the fields and entities is not relevant for the layout. However, the nesting of entities determines the view of the component on the data and is important. In this case a down view on ORDER-ORDERLINE is created. 

![Component Structure of SALESS_ORDER with ORDERLINE](../images/structureOrderline.png)

  2. Copy the ORDERLINE entity and fields to the layout.

     1. Choose Copy as HTML from the context menu.

     2. Select the ORDERLINE entity and all its labels and fields. Choose Horizontal Table for the Layout Style, then click OK. 

![Copy Uniface Objects to Clipboard: ORDERLINE entity and fields](../images/copyHtmlOrderline.png)

     3. In the Layout Editor position the cursor in the first Input field, then click on the right arrow of the table editing icons.

These icons enable you to easily insert or delete a column in a table.

![Icon for inserting columns in Layout Editor](../images/insertColumnIconUsp.png)

A (very narrow) column is inserted to the right of the fields. To make it more visible, type a few spaces.

     4. Drag with the mouse to select all the cells of the new column, then right-click and choose Join Selected Cells from the context menu.

     5. Paste the ORDERLINE entity and fields into this new cell.

![Layout of SALESS_ORDER with ORDERLINE](../images/layoutUspOrderline.png)

  3. Change the vertical alignment of the ORDERLINE table to Top.

     1. Position the cursor in one of the ORDERLINE labels. 

     2. In the Selection Bar, select the <td> element containing the ORDERLINE table.

![Layout Editor Selection Bar](../images/selectionBarUsp2.png)

     3. Choose Table ► Table Properties from the Layout Editor menu. 

     4. Go to the Cells tab, and change the Vertical Content Alignment to Top, then click OK.

![Table Properties dialog with Vertical alignment of Cell set to Top](../images/tablePropsUspOrderline.png)

  4. Create occurrence control fields to add and delete ORDERLINE occurrences.

     1. In the Structure Editor, add a field to ORDERLINE, rename it to ADD_LINE_BTN and set the properties as follows.

Field Property |  Value  
---|---  
Field Name |  ADD_LINE_BTN  
Initial Value |  Add line  
Widget Type |  Button  
Characteristics |  Control  
Interface |  C8  
Proc in <Detail> trigger | 
            
            ; Detail trigger of ADD_LINE_BTN
            ;Add an orderline 
            creocc "ORDERLINE", -1    ; Add order line at the end
            ORDERNUM.ORDERLINE=ORDERNUM.ORDERS
            return 0  
  
     2. Add another field to ORDERLINE, rename it to DEL_LINE_BTN and set the properties as follows.

Field Property |  Value  
---|---  
Field Name |  DEL_LINE_BTN  
Initial Value |  Delete  
Widget Type |  Button  
Characteristics |  Control  
Interface |  C8  
Proc in <Detail> trigger | 
            
            ; Detail trigger of DEL_LINE_BTN
            ; Remove current occurrence
            remocc "<$entname>",   ; Mark occurrence for deletion
            store/e "ORDERLINE"    ; store the data
            if($status !=0)               ; if an error occurred
               putmess "Store error"      ; generate a message
            else                          ; otherwise success
               putmess "Store successful" ; generate a message  
               commit
            endif
            return 0  
  
  5. Copy the ADD_LINE_BTN to the layout.

The Add Line button needs to be repeated for each ORDER occurrence. It therefore needs to be located in the same table row as the occurrence representation.

     1. In the Structure Editor, copy the ADD_LINE_BTN as HTML, choosing  Layout in HTML format in the dialog.

     2. In the Layout Editor, position the cursor in the table cell containing the ORDERLINE entity, before the inner table, and paste the HTML for the ADD_LINE_BTN field.

![Tip icon](../images/tip_icon.jpg)Tip: To position the cursor in front of the inner table, first put in one of the inner table cells, then select the <x-entity> in the Selection Bar and click the left arrow. 

![Layout of SALESS_ORDER with Add Line button](../images/layoutAddLineBtn.png)

  6. Copy the DEL_LINE_BTN to the layout.

The Delete button for the ORDERLINE needs to be repeated for each ORDERLINE, so it needs to be positioned in the row representing the ORDERLINE occurrence.

     1. In the Layout Editor, create another column to the right of the LINE_TOTAL field in the ORDERLINE entity.

     2. Insert the DEL_LINE_BTN in the second cell of the new column.

![Layout of SALESS_ORDER, showing DELETELINE_BTN](../images/layoutDelLineBtn.png)

  7. Create an occurrence control button to delete the current order.

     1. In the Structure Editor, add a field to the ORDERS entity with the following properties and Proc:

Field Property |  Value  
---|---  
Field Name |  DEL_ORDER_BTN  
Initial Value |  Delete Order  
Widget Type |  Button  
Characteristics |  Control  
Interface |  C8  
Proc in <Detail> | 
            
            ; Remove current occurrence
            remocc "ORDERS", 0  
            callfieldtrigger "DETAIL", "SAVE_BTN.CONTROLS.SALES"
            return 0  
  
![Tip icon](../images/tip_icon.jpg)Tip: Rather than repeat the instructions already coded in another Detail trigger, you can use the callfieldtrigger command to call the trigger.

     2. Copy DEL_ORDER_BTN as HTML and paste it beside the Add Line button in the layout.

The Delete button for the ORDERS entity needs to be repeated for each occurrence of an order, so it needs to be positioned in the row representing the ORDERS occurrence. At runtime, the button is added to every occurrence of the ORDERS entity. Pressing the button deletes the occurrence to which it belongs.

  8. Compile and test the static server page. 

     1. After compiling, go to the browser and press F5 to refresh the SALESS_ORDER.

     2. Click Retrieve to retrieve the orders you created in the previous step.

     3. For each order, fill in some data in the empty order line, and click Add Line to add additional ORDERLINE, then click Save to save the data..

     4. Delete an order line. To confirm that it is deleted from the database, press Clear, then Retrieve.

![SALESS_ORDER after creating and saving order lines](../images/chromeOrderUsp2.png)

**Previous topic:** [Add Entity Control Buttons](tutorialWebUsp_AddEntityControls.md "In this step, we add buttons to the static server page so that we can create, save, and retrieve data. We also enable field validation and provide feedback to the user on the success and errors.")

**Next topic:** Add Proc to Automatically Calculate Totals