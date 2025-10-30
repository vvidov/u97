[📋 Table of Contents](../toc.md)

---

# Add Total Calculation and Delete Controls

In this step, we complete the DSP by adding some Proc to calculate totals, and some buttons so you can delete ORDERLINE and ORDER entities. 

Add Proc code to the Pre Save Occurrence trigger of the ORDER entity to calculate the totals for the TOTAL and LINE_TOTAL fields, and add occurrence control buttons to delete orders and order lines. Change the layout so that the Order Total is underneath the Line Totals, and add a title to be displayed in the browser tab. Compile and test again, deleting orders and order lines, and noticing the effect on the totals.

  1. Edit the title displayed in the browser tab. 

     1. In the Layout Editor, click the Source view.

     2. Edit the content of the <title> element, changing the title to `Maintain Sales Orders`.

![Chnage the title of the DSP in Source view](../images/dspTitle.png)

  2. Add the following Proc code to the Pre Save Occurrence trigger of ORDERS to calculate the totals of the ORDERLINEs and ORDERS:
         
         ;Pre Save Occurrence trigger of ORDERS
         TOTAL.ORDERS = 0                         ;initialize field value
         forentity "ORDERLINE"                   ;loop through each ORDERLINE entity
           LINE_TOTAL = UNIT_PRICE * QUANTITY    ;calculate the LINE_TOTAL
           TOTAL += LINE_TOTAL                   ;calculate the TOTAL
         endfor

The Pre Save Occurrence trigger is fired on the server for each occurrence of entity ORDER while generating a web response (websave), so it is a good place to synchronize and recalculate the totals.

![Note icon](../images/note_icon.gif)Note: In a subsequent tutorial we will show how you can perform this calculation in the browser without requiring a round trip to the server.

  3. Enhance the layout to display TOTAL.ORDERS under LINE_TOTAL.ORDERLINE.

     1. In the Layout Editor, position the cursor in the LINE_TOTAL (StaticText) field.

     2. Click on the add row below icon to add a row to the table bound to the ORDERLINE occurrence.

![inserting a row below the current location](../images/layoutInserRow.png)

     3. Select the first four cells of the new row and choose Join Selected Cells from the context menu.

     4. Click on the TOTAL field of entity ORDERS.SALES and use the Selection Bar to select the <span> element. Then use Cut to remove the selected element to the clipboard and Paste to copy it into the cell below the LINE_TOTAL.ORDERLINE field.

     5. Select the label object for the TOTAL field, and cut and paste it into the joined cell. 

     6. Using the Formatting toolbar of the Layout Editor, apply Bold formatting to the label, and align it to the right. Align the LINE_TOTAL field and label to the right as well.

     7. Select the empty cells in the ORDERS entity, right-click and choose Table Delete ► Cells.

The resulting layout looks like this:

![Graphical content.](../images/layoutDspMoveTotalFld.png)

  4. Create an occurrence control button to delete the current order line.

     1. In the Structure Editor, add a field to the ORDERLINE entity with the following properties and Proc:

Field Property |  Value  
---|---  
Field Name |  DEL_LINE_BTN  
Initial Value |  Delete  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
Proc in <Detail> | 
            
            ; Detail trigger of DEL_LINE_BTN
            ;Remove current occurrence
            public web
            remocc "<$entname>", 0  ;Mark occurrence for deletion  
  
![Note icon](../images/note_icon.gif)Note: The Proc code only marks the occurrence for deletion; there is no store done. Refreshing the data, will show the occurrence again, unless you save the modified order.

     2. In the Layout Editor, create another column to the right of the LINE_TOTAL field in the ORDERLINE entity.

     3. Insert the DEL_LINE_BTN Uniface object in the middle cell of the new column.

![Graphical content.](../images/layoutDspDelLineBtn.png)

  5. Create an occurrence control button to delete the current order.

     1. In the Structure, add a field to the ORDERS entity with the following properties and Proc:

Field Property |  Value  
---|---  
Field Name |  DEL_ORDER_BTN  
Initial Value |  Delete Order  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
Proc in <Detail> | 
            
            ;Detail trigger of DEL_ORDER_BTN
            ; Remove current occurrence
            public web
            remocc "ORDERS", 0  
            callfieldtrigger "DETAIL", "SAVE_BTN.ORDERS.SALES"
            return 0  
  
![Tip icon](../images/tip_icon.jpg)Tip: Rather than repeat the instructions already coded in another Detail trigger, you can use the callfieldtrigger command to call the trigger.

     2. Copy DEL_ORDER_BTN as HTML and paste it beside the Add Line button in the layout.

The Delete button must function in the context of the current occurrence, so it needs to be located within the <tr> tag that defines the occurrence. At runtime, the button is added to every occurrence of the ORDER entity. Pressing the button deletes the occurrence to which it belongs.

![Graphical content.](../images/layoutBtnDelOrder.png)

  6. Compile the DSP and test it. Retrieve orders, add and delete order lines, delete orders.

     1. Notice that line and order totals are recalculated when you add and delete order lines and when you store the data.

     2. Delete an order line, then click Clear, then click Retrieve.

Notice that the deleted order line is back. This is because remocc only marks the occurrence for deletion, it does not actually delete it. To do this, you need to save the modification, as was done in the Delete Order Proc code,

![Graphical content.](../images/chromeDspSALESW_ORDER3.png)

**Previous topic:** [Add Order Lines and an Occurrence Control Button](tutorialWeb1_AddOrderlines.md "In this step, we add the ORDERLINE entity to the component, and a button to add order lines to an Order occurrence. We'll also add a bound error element to report syntax errors.")