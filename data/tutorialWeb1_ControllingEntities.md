[📋 Table of Contents](../toc.md)

---

# Add Entity Control Buttons

In this step, we add buttons to the dynamic server page so that we can create, save, and retrieve data.

Although the user may be able to enter data in the web page, it is not possible to actually save this data. Browsers do not recognize GOLD key combinations to invoke actions such as Store and Retrieve, so you need to explicitly add buttons that can perform these functions.

  1. In the Component Editor, add a field called SAVE_BTN after the TOTAL field.

     1. In the Structure, select the TOTAL field.

     2. Click the icon to insert a field after the current object.  ![Icon: Insert field after current object](../images/icAddFieldAfter.png)

Alternatively, right-click and choose Insert Field ► After from the pop-up menu. 

     3. Rename the field to `SAVE_BTN`.

     4. Double-click the field to edit its properties.

     5. Change the following field properties as indicated:

Property |  Value |  Remarks  
---|---|---  
Initial Value |  Save |  Used as button text at runtime  
Widget Type |  CommandButton |   
Characteristics |  Control |  This button does not have to be repeated for every entity occurrence.  
Interface(Shorthand)  |  C8 |  Define a field length to prevent compiler warning messages.  
  
![SAVE_BTN properties](../images/btnSaveProps.png)

  2. Create two more control fields, CLEAR_BTN and BTN_RETRIEVE, setting the properties as follows:

Clear button:

Property |  Value  
---|---  
Field Name |  CLEAR_BTN  
Initial Value |  Clear  
Widget Type |  CommandButton  
Characteristics |  Control  
Interface |  C8  
  
Retrieve button:

Property |  Value  
---|---  
Field Name |  RETRIEVE_BTN  
Initial Value |  Clear  
Widget Type |  CommandButton  
Characteristics |  Control  
Interface |  C8  
  3. Program the behavior of the SAVE_BTN field. 

     1. In the Structure of the Component Editor, select the SAVE_BTN field.

     2. In the Triggers, select the <Detail> trigger. 

     3. Add the following Proc instructions in the Proc editor:
            
            ;DETAIL Trigger of SAVE_BTN 
            public web             ;trigger can be called from browser
            store/e "ORDERS"        ;saves ORDERS entity data to database
            if ($status < 0)       ;error handling
              ; display message in browser
              webmessage/error "Store failed ($status = %%$status%%%)" 
              rollback
            elseif ($status = 1)
              webmessage/info "No modifications"
            else
              commit
              if ($status < 0)
                webmessage/error "Commit failed ($status = %%$status%%%)"
                rollback
              else
                webmessage/info "Store succeeded"
              endif
            endif
            return 0

In this code:

        * public web declares that the trigger can be invoked from the browser.

        * store is the actual store instruction, which saves all data in the fields of the ORDER entity to the database.

        * webmessage instructs the browser to show a text dialog with the provided text. In web applications, it is not always clear whether an action was successful or not. Sometimes you dont see anything change, even though an action was executed, so you need to provide a feedback mechanism.

        * The rest is error handling. return 0 explicitly exits the trigger to avoid further implicit error handling.

  4. Program the the behavior of the CLEAR_BTN and RETRIEVE_BTN fields.

     1. For the CLEAR_BTN field, add the following Proc code to the <Detail> trigger
            
            ; DETAIL Trigger of CLEAR_BTN
            public web  ;trigger can be called from browser
            ; Scope defines data to be included in communication 
            ; between browser and server
            scope       
              output    ;data (empty occurrence) expected back from the server
            endscope
            
            clear/e "<$entname>" ;empty the entity
            if ($status < 0)     ;error handling
              webmessage/error "Clear failed ($status = %%$status%%%)"
            endif
            return 0

In this Proc code:

        * public web declares that the trigger can be invoked from the browser.

        * The scope block declares the data that is to be sent or received from the server. Because no input scope is declared, no data will be sent from the browser to the server. However, the output scope declaration means that a response is expected from the server to the browserin this case an empty entity. 

        * clear is the statement to empty the entity

     2. For the RETRIEVE_BTN field, add the following Proc code to the <Detail> trigger:
            
            ;DETAIL Trigger of RETRIEVE_BTN 
            public web                      ;trigger can be called from browser
            retrieve/e "<$entname>"   ;retrieve data
            if ($status < 0)
              ; display message in browser
              webmessage/error "Retrieve failed ($status = %%$status%%%)"  
            endif
            return 0

  5. Add the buttons to the HTML layout.

The buttons need to control the entity and not a specific occurrence. To represent this in the user interface, the buttons should be positioned outside of the occurrence repetition. This results in only one set of buttons instead of a set of buttons per occurrence.

The entity is bound to the outermost table, and the first row in the table (the <tr> element) is bound to the occurrence repetition. The first <tr> element and all of its content (a cell containing another table) is repeated for every occurrence of the entity. 

To insert the buttons inside the entity but outside the occurrence you need to add another row to the outer table and position the buttons there:

     1. In the Layout Editor, use the mouse to select the first label. 

The selection bar indicates that the label element is selected. 

     2. Use the selection bar to select the <td> element. 

The cell element of the outer HTML table is now selected.

     3. With the cell element selected, from the menu select Table ► Insert ► Row Above to insert a row above the current one.

A row and an additional cell is generated.

     4. Place the cursor inside the newly-created first row, which contains only one cell. Right-click and select Insert Uniface Objects.

     5. In the Insert Uniface Objects dialog, select the three buttons and click OK.

![Note icon](../images/note_icon.gif)Note: Even though we defined these widgets as CommandButtons, they are represented in the layout as Input Element placeholders. This is because the actual HTML control that will be displayed in the browser is generated at runtime.

![ORDER_DSP layout with buttons](../images/layoutEntityControls.png)

  6. Change the alignment of the field labels.

     1. Select the column containing the labels.

Right-click and select Table Select ► Column. Alternatively, Use Shift+Click or Ctrl Drag to select the column cells.

     2. Choose Table ► Table Properties from the Layout Editor menu. 

     3. Go to the Cells tab, and change the Horizontal Content Alignment to Left, then click OK.

![Table Properties dialog with Vertical alignment of Cell set to Top](../images/tablePropertiesCellAlignLeft.png)

  7. Compile and test the component.

     1. Compile the DSP.

     2. Refresh the browser (F5).

You can see that the button placeholders used in the layout editor have been replaced by fully-functional buttons, including the correct button text.

![SALESW_ORDER with Store, Clear, and Retrieve buttons, running in browser](../images/chromeDspEntityButtons.png)

  8. If the buttons are not added to the page, the component definition may be cached by the Uniface Server. To correct this:

     1. In the Structure Tree, double-click the root node to start the Define Component Properties dialog. 

     2. Select Drop Component from Memory. This forces the component to be reloaded every time it is activated. 

     3. Compile the DSP again and refresh the browser. 

  9. Update data in the database.

     1. Enter some values in the data fields and click Store.

A message is displayed to indicate the store succeeded.

![Store succeeded message](../images/webmessageSuccess.png)

     2. Click Clear to empty the data from the page. 

     3. Enter data for a new order and click Store. 

     4. Repeat the Clear, enter data, and Store steps to create several orders.

     5. Click Retrieve to retrieve all created occurrences.

**Previous topic:** Create a Dynamic Server Page for the User Interface

**Next topic:** [Add Order Lines and an Occurrence Control Button](tutorialWeb1_AddOrderlines.md "In this step, we add the ORDERLINE entity to the component, and a button to add order lines to an Order occurrence. We'll also add a bound error element to report syntax errors.")