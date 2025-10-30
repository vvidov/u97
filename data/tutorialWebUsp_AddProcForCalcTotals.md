[📋 Table of Contents](../toc.md)

---

# Add Proc to Automatically Calculate Totals

In this step, we add Proc code to calculate the order line and order totals. 

The TOTAL and LINE_TOTAL fields are non-database fields, so even if you enter values, they are not saved. Instead, we can have them calculated automatically every time data is saved or retrieved. 

  1. Make the TOTAL.ORDERS and LINE_TOTAL.ORDERLINE fields non-editable.

     1. Double-click the TOTAL field to open the properties dialog.

     2. Set Syntax to Shorthand and click the >> button beside the edit box.

     3. In the Define Field Syntax dialog, clear the Edit check box and click OK.

![Define Field Syntax form with Edit checkbox cleared](../images/totalFieldSyntax.png)

The field Syntax property now shows the NED shorthand code for non-editable.

![FIELD properties of TOTAL.ORDER field, with Syntax set to NED](../images/totalFieldProps.png)

     4. Click OK, then repeat these steps for the LINE_TOTAL field.

  2. Add the following Proc code to the Local Proc Modules trigger of SALESS_ORDER to calculate the totals of the ORDERLINE and ORDERS entities:
         
         ;Local Proc Modules trigger
         entry calcTotals
         variables
                 numeric vPos
         endvariables
          
          vPos = $curocc("ORDERLINE.SALES")
          forentity "ORDERS"
            TOTAL=0                                ;initialize the value of TOTAL
             forentity "ORDERLINE.SALES"            ;loop through each ORDERLINE
             LINE_TOTAL=UNIT_PRICE*QUANTITY ;calculate LINE_TOTAL
             TOTAL+=LINE_TOTAL              ;calculate TOTAL
            endfor
           endfor
          setocc "ORDERLINE.SALES", vPos
         end

  3. Modify the <Detail> triggers of the SAVE_BTN and RETRIEVE_BTN fields to call the calcTotals entry.

Add the line call calcTotals as shown in the following code:

Field  |  Proc in Detail Trigger   
---|---  
SAVE_BTN  | 
         
         store/e "ORDERS"               ; store the data
         if($status !=0)               ; if an error occurred
            putmess "Store error"      ; generate a message
         else                          ; otherwise success
            putmess "Store successful" ; generate a message  
            commit
         endif
         **call calcTotals**
         return 0  
  
RETRIEVE_BTN  | 
         
         retrieve/e "ORDERS"
         **call calcTotals**
         putmess "%%$hits("ORDERS") records retrieved."
         return 0  
  
  4. To provide a better title in the tab of the browser: 

     1. In the Structure, right-click the root node of the component and choose Server Page Properties from the menu.

     2. Provide a value for the Title, such as `Maintain Orders`.

![Give the USP a title.](../images/changeUspTitle.png)

  5. Compile the USP and test it. 

Notice that line and order totals are recalculated when you retrieve and save data, and when you delete orders. 

![SALESS_ORDER showing total calculations](../images/chromeOrderUsp3.png)

**Previous topic:** [Add Order Lines and Occurrence Controls](tutorialWebUsp_AddOccurrenceControls.md "In this step, we add the ORDERLINE entity to the SALESS_ORDER component, and control buttons that enable you to add and delete order lines and orders.")