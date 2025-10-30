[📋 Table of Contents](../toc.md)

---

# Add Entity Control Buttons 

In this step, we add buttons to the static server page so that we can create, save, and retrieve data. We also enable field validation and provide feedback to the user on the success and errors.

Although the user may be able to enter data in the web page, it is not possible to actually save this data. Browsers do not recognize GOLD key combinations to invoke actions such as Store and Retrieve, so you need to explicitly add buttons that can perform these functions.

  1. Add a non-modeled entity CONTROLS to the component structure.

The component structure determines the data structure available to the component for database I/O and procedural processing.

     1. Select the root node in the Structure tree of the Component Editor, right-click and choose Insert Entity ► As Child. 

     2. Select the created entity node and, from the context menu, choose Rename.

     3. Select SALES as the model name and enter CONTROLS as the entity name.

The Structure tree now shows an entity node with name CONTROLS.SALES. 

  2. Add control buttons to the CONTROLS entity.

     1. In the Structure pane of the Component Editor, select the CONTROLS.SALES entity, then click the icon for Insert Field as Child.  ![Graphical content.](../images/insertFieldChild.gif)

     2. Rename the field to RETRIEVE_BTN.

     3. Change the following field properties as indicated:

Property |  Value |  Remarks  
---|---|---  
Initial Value |  Retrieve |  Used as button text at runtime  
Widget Type |  Button |   
Characteristics |  Control |  This button does not have to be repeated for every entity occurrence.  
Interface |  C8 |  Define a shorthand code for the field length to prevent compiler warnings about assume field length.  
  
![Properties of RETRIEVE_BTN field](../images/retrieveBtnProps.png)

     4. Create two more control fields for Save and Clear, setting the properties as follows:

     5. Rename the fields and set their properties as follows:

Name |  Widget Type |  Initial Value |  Characteristics |  Interface  
---|---|---|---|---  
SAVE_BTN |  Button |  Save |  Control |  C8  
CLEAR_BTN |  Button |  Clear |  Control |  C8  
  
![Tip icon](../images/tip_icon.jpg)Tip: You can use the Toolbar icon  ![Graphical content.](../images/icInserFieldAfter.png) to add a field before the current object.

![Structure of SALESS_ORDER showinc ORDERS and CONTROLS entities](../images/structureUspOrderControls.png)

  3. Program the <Detail> triggers of the Button fields to perform the desired actions.

Button name |  Proc instructions in the <Detail> trigger  
---|---  
RETRIEVE_BTN | 
         
         retrieve/e "ORDERS"  ;retrieve the data
         putmess "%%$hits("ORDERS") records retrieved"
         return 0  
  
SAVE_BTN | 
         
         store/e "ORDERS"               ; store the data
         if($status !=0)               ; if an error occurred
            putmess "Store error"      ; generate a message
         else                          ; otherwise success
            putmess "Store successful" ; generate a message  
            commit
         endif
         return 0  
  
CLEAR_BTN | 
         
         clear ; remove data from the component
         return 0  
  
  4. Add the buttons to the web layout, above the table representing the ORDER entity.

     1. In the Layout Editor, position the cursor in the first label. 

The selection bar indicates that the label element is selected. 

     2. In the selection bar, select the <x-entity> element, then press the left arrow key. 

This positions the cursor before the <x-entity> element.

     3. In the Server Page Layout Editor, choose Insert ► Insert Uniface Object. 

     4. Select the CONTROLS entity, occurrence and the button fields.

     5. In the Copy as HTML dialog, choose the Unformatted layout style Max occ to 1, then click OK. 

![Copy the control buttons as HTML](../images/copyHtmlControls.png)

This adds the buttons above the ORDERS table. Notice that the button fields display the label SubmitQuery. At runtime, the correct labels are shown.

![Layout of SALESS_ORDER showing control buttons](../images/layoutOrderUspControls.png)

  5. Enable field validation.

The primary key field is defined as a mandatory field, so to prevent invalid data being submitted to the web application server, Uniface provides JavaScript code that validates the data when it is submitted. By default, this code is commented out. To enable it:

     1. Click the Source tab to display the source code view.

     2. Locate the comment that starts with Enable the following section ...: inside the head element.

For readability, format the comment onto separate lines:

![Comment: Enable the following comment to enable browser field syntax checking](../images/layoutSourceSyntaxCheckingCode.png)

     3. Cut and paste the closing comment tag \--> after ...syntax checking:.

  6. Add a field to the layout to display any messages generated by putmess.

In a web application, it can sometimes be difficult to see if an action was successful or if an error occurred. Unlike a Uniface client/server application, there is no status bar or accessible message frame. One way to provide this feedback is to define a field to show this message in the layout. 

     1. In the Source view, position the cursor before the <x-entity name="ORDERS.SALES"> element.

     2. Add the following HTML code:
            
            <br/>
            <pre><x-subst type="function" name="$putmess">Message</x-subst></pre>

The value Message is only visible in the Layout Editor. At runtime, it is empty unless a message is sent to the message frame.

It is possible to use other Proc functions in using the <x-subst type="function"> construction. For more information, see <x-subst type="function">.

     3. Return to the normal view.

The layout will now look like this:

![Layout of SALESS_ORDER showing entity controls and message field.](../images/layoutWIthMessageField.png)

  7. Compile and test the static server page.

     1. Click the compile icon to compile the component, then click the test icon, click OK to test the server page. 

Alternatively, if your browser is still open with the SALESS_ORDER running, click F5 to refresh the page.

     2. Enter some data in the fields and click the Save button.

For example, enter some alphabetic characters in the Order ID field. When you click Save, the field turns red.

![SALESS_ORDER showing syntax validation error](../images/chromeOrderUspError.png)

     3. Correct the data and click Save again.

![Stored record in SALESS_ORDER](../images/chromeOrderUspSuccess.png)

     4. Click Clear to clear the ORDER data, then click Retrieve.

The record you just entered should be retrieved.

![Note icon](../images/note_icon.gif)Note: If you have already completed other tutorials, you will have data other records retrieved as well.

**Previous topic:** Create a Static Server Page

**Next topic:** Add Order Lines and Occurrence Controls