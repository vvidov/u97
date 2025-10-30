[📋 Table of Contents](../toc.md)

---

# Define and Activate a Web Operation

In this step, we will create a web operation to calculate the order total, and then activate this calculation from the OnChange web triggers.

Like web triggers, web operations are executed in the browser and coded in JavaScript. They can be activated using the activate function provided by the Uniface JavaScript API.

  1. In the Operations container of the SALESW_ORDER component, add the code:
         
         weboperation calcTotals   ; run at client
           javascript            //; implement in JavaScript
         
            var orderocc, occs, occ, index, total, subtotal;
            // ; In weboperations, 'this' (the current object) is always the uniface.Instance 
         
            // ; get the ORDERS occurrence:
            orderocc = this.getEntity("ORDERS.SALES").getOccurrence(0);       
         
            // ; get array of ORDERLINE occurrences in ORDER
            occs  = orderocc.getEntity("ORDERLINE.SALES").getOccurrences();   
         
            // ; initialize total so that JavaScript knows it is a number
            total = 0;   
           
            // ; loop through each ORDERLINE occurrence in the array          
            for (index=0;index<occs.length;index++)      //iterate through the array
              {   //take the occurrence at the index position in the array:
                  occ = occs[index];         
         
                  //get the value of LINE_TOTAL and convert it to a number
                  subtotal = Number(occ.getField("LINE_TOTAL").getValue()); 
         
                  //add the line total to the total
                  total =  total + subtotal; 
                  total = Round(total,2);
              
              }
            //; assign total to TOTAL.ORDERS
            orderocc.getField("TOTAL").setValue(String(total));
         
          endjavascript
         end; calcTotals

The current object in web operations is always the uniface.Instance, so you need to start with that to get the specific ORDERS occurrence (orderocc) that you want. Keeping in mind the hierarchy of Uniface JavaScript objects, this means you must first get the Entity, and then the Occurrence. In this case there is only one occurrence, so we can simply specify occurrence 0 (.getOccurrence(0)). 

Once you have the ORDER occurrence, you need to get all the occurrences of ORDERLINE. These are returned as an array, which you can loop through using the JavaScript for command, get the value of LINE_TOTAL (subtotal) and add it to the order total. 

  2. In the OnChange triggers of UNIT_PRICE and QUANTITY, add the following code before the endjavascript statement:
         
            // ; activate the calcTotals weboperation
            this.getInstance ().activate("calcTotals");

  3. Change the Detail trigger of DEL_LINE_BTN to a web trigger.

The Detail trigger can run on the server or on the client. The current DEL_LINE_BTN Detail trigger runs on the server. All it does is mark an occurrence for deletion. The occurrence is already available in the client, so it makes sense to mark it for deletion in the client rather than the server. 

     1. Delete or comment out the existing code in the Detail trigger of DEL_LINE_BTN.

     2. Add the following code to this trigger:
            
            webtrigger ;execute this trigger in the browser
            javascript  // ;following code is JavaScript
              
              // ;mark the current ORDERLINE (the parent of the DEL_LINE_BTN field) for deletion
              this.getParent().remove();
            
              // ;recalculate the ORDER total
              this.getInstance ().activate("calcTotals");
            
            endjavascript
            end

You can use the webtrigger statement in the Detail trigger to indicate that it will be run in the browser. (There is no need to specify the trigger name.)

The DEL_LINE_BTN field is part of an occurrence, so to remove the occurrence you can use the getParent() function and then the remove() function of the Occurrence JavaScript object.

Removing an order line affects the value of the order total, so we can activate the calcTotals operation again.

  4. Compile SALESW_ORDER, then test SALESW_ORDERLIST.

Notice that both the Line Order and order Total field are now updated every time you change the value of a Unit Price or Quantity field (and press Enter or leave the field), or delete an order line.

Although not visible, a removed occurrence remains available in the browser until it is synchronized with the server. For example, if you delete an order line and then click the Details button of the order again, the removed occurrence is displayed again. The occurrence is deleted permanently only when you click the Save Order button.

This is the last step in this tutorial. There are, of course, more ways in which you can improve and streamline this application. For example, you could calculate order lines as well as the whole order in the calcTotals web operation. This would eliminate the code duplication in the OnChange triggers of UNIT_PRICE and QUANTITY without affecting performance.

**Previous topic:** [Add a User-Defined JavaScript Function](tutorialWeb3_AddUserDefineJavaScript.md "In this step, we add a JavaScript function to correct rounding errors that can occur in computer calculations.")