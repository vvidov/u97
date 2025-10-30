[📋 Table of Contents](../toc.md)

---

# Add Order Lines and an Occurrence Control Button

In this step, we add the ORDERLINE entity to the component, and a button to add order lines to an Order occurrence. We'll also add a bound error element to report syntax errors.

An order should contain order lines, and it must be possible to add multiple order lines. To do this, you need to add the ORDERLINE entity to the DSP, and add another button, which will add lines to each order. Unlike the entity control buttons, which operate outside the occurrence context, this is an occurrence button that works within the occurrence context.

Add the ORDERLINE entity to component structure, and copy it as a horizontal HTML table to the layout. Define a control button to add order lines to the order. This button is specific to the ORDER occurrence and must be repeated for each order. Compile and test again, adding order lines to the orders.

  1. In the SALESW_ORDER component, add the ORDERLINE entity to the component structure. To do so:

     1. In the Structure of SALESW_ORDER, select the TOTAL field and insert an entity after it.

     2. Rename the entity to ORDERLINE. 

     3. With ORDERLINE selected, select Edit ► Load Fields.

     4. In the Load Fields dialog, select all fields except for ORDERNUM.

This is the foreign key to the ORDER entity and always contains the same value as field ORDERNUM of entity ORDERS.SALES. 

![Load Fields for ORDERLINE entity](../images/loadFieldsORDERLINE1.png)

     5. Make sure Include Labels is checked and click OK.

In the Component Structure, the order of the fields and entities is not relevant for the layout. However, the nesting of entities determines the view of the component on the data and is important. In this case a down view on ORDERS-ORDERLINE is created. 

![Component structure of SALESW_ORDER, with ORDERS and ORDERLINE entities and fields](../images/structureDspOrderline.png)

  2. Copy the ORDERLINE entity and fields to the layout.

     1. In the Copy Uniface Objects to Clipboard dialog, select the ORDERLINE entity and all its labels and fields. Choose Horizontal Table for the Layout Style, then click OK. 

![Copy the ORDERLINE entity and fields as HTML](../images/copyHtmlDspOrderline.png)

     2. In the Layout Editor position the cursor in the first EditBox field, then click on the right arrow of the table editing icons.

These icons enable you to easily insert or delete a column in a table.

![Graphical content.](../images/layoutInsertColumn.png)

A (very narrow) column is inserted to the right of the fields. To make it more visible, type a few spaces.

     3. Drag with the mouse to select all the cells of the new column, then right-click and choose Join Selected Cells from the context menu.

![Selecting the newly-create column](../images/layoutSelectColumn.png)

     4. Paste the ORDERLINE entity and fields into this new cell.

![Horizontal table for ORDERLINE entity inserted in cell of ORDER entity table](../images/layoutDspOrderline.png)

  3. Change the vertical alignment of the ORDERLINE table to Top.

     1. Position the cursor in one of the ORDERLINE labels. 

     2. In the Selection Bar, select the <td> element containing the ORDERLINE table.

![Selection bar](../images/selectionBarOrderlineLabel.png)

     3. Choose Table ► Table Properties from the Layout Editor menu. 

     4. Go to the Cells tab, and change the Vertical Content Alignment to Top, then click OK.

![Table Properties dialog with Vertical alignment of Cell set to Top](../images/tablePropertiesCellAlign.png)

  4. Create a control field to add ORDERLINE occurrences to the ORDER.

     1. In the Structure Editor, add a field to ORDERLINE, rename it to ADD_LINE_BTN and set the properties as follows.

Field Property |  Value  
---|---  
Field Name |  ADD_LINE_BTN  
Initial Value |  Add line  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
     2. Add the following Proc to the <Detail> trigger of ADD_LINE_BTN to create another occurrence of ORDERLINE
            
            ; Detail trigger of ADD_LINE_BTN
            ;Add an orderline 
            public web
            creocc "ORDERLINE", -1    ; Add a order line at the end
            ORDERNUM.ORDERLINE=ORDERNUM.ORDERS
            return 0

  5. Copy the ADD_LINE_BTN field to the layout.

The Add Line button works in the context of an occurrence and it needs to be repeated for each ORDER occurrence. It therefore needs to be located in the same table row as the occurrence representation.

     1. In the Component Editor, copy the ADD_LINE_BTN as HTML, choosing Layout in HTML format in the dialog.

     2. In the Layout Editor, position the cursor in the right table cell, before the inner table, and paste the HTML for the ADD_LINE_BTN field.

![Graphical content.](../images/layoutAddLinesBtn.png)

  6. Add elements to report errors for the ORDERNUM.ORDERS and ORDERLINE_NUM fields.

     1. Select the ORDERNUM field, then switch to the Source view.

     2. Position the cursor after the HTML element bound to the ORDERNUM field, which is: 

<input id="ufld:ORDERNUM.ORDERS.SALES" value="Editbox">

     3. Add the following element definition: <span id="uflderror:ORDERNUM.ORDERS.SALES"/>.

This is a span element bound to a field error element that has the same name as the field.

     4. Now locate the ORDERLINE_NUM field, and add the following span element after it:

<span id="uflderror:ORDERLINE_NUM.ORDERLINE.SALES"/>

  7. Compile and test the DSP.

     1. Compile the DSP.

     2. In the browser, press F5 to refresh the ORDER_DSP.

![Graphical content.](../images/chromeDspOccBtnAddLine.png)

     3. Enter characters instead of numbers in the Order Number and Line Number fields. 

An error message describing the error is now displayed.

![Synatax error messages displayed for ORDERNUM and ORDERLINE_NUM fields](../images/syntaxErrorMessages.png)

     4. Click Clear, then Retrieve to retrieve the orders you created in the previous step.

     5. For each order, fill in some data in the empty order line. Repeat to add additional order lines and data. 

     6. Click Save to save the data.

**Previous topic:** Add Entity Control Buttons

**Next topic:** Add Total Calculation and Delete Controls