[📋 Table of Contents](../toc.md)

---

# Edit DSPs to Display Details

To enable the user to display the details of a specific order, add a Details button to the SALESW_ORDERLIST component. The button calls an operation on the SALESW_ORDER to do so. The scope statement ensures that the required data is included in each server request and response.

In this step, we will add a Details button in the master DSP (SALESW_ORDERLIST) which displays the details of the selected ORDER in the detail DSP (SALESW_ORDER).

The SALESW_ORDER component already contains the complete data structure needed to retrieve and display ORDERs, so we will create an operation there, which can be activated by the SALESW_ORDERLIST.

  1. Open the SALESW_ORDER component, adding the following Proc code in the component's Operations trigger, and then compile the component.

This operation retrieves the ORDERS (and ORDERLINE) data for a specific ORDERNUM, which is expected as an input parameter.
         
         operation showDetails ; in SALESW_ORDERLIST
         partner web   ; ![Reference to callout number 1](../images/zzCallout1.png) operation cannot be called directly from browser, 
                       ; but can be included from public web trigger or operation 
         
         scope         ; ![Reference to callout number 2](../images/zzCallout2.png)
           output      ;  server will send data to browser, but will not receive browser input         
         endscope
         
         params
           string pOrderId : IN   ; ORDERNUM is expected as input parameter 
                                  ; when operation is activated.
         endparams
         
         ; retrieve the ORDERS with the specified ORDERNUM:
           if (pOrderID != "")
             ORDERNUM.ORDERS = pOrderId
             retrieve/e "ORDERS"
             if ($status < 0)
               webmessage/error "Retrieve failed ($status = %%$status%%%)"
               return -1
             endif
           else
             webmessage/error "No Order Number specified."
             return -1
           endif
           return 0
         end; end showDetails

![Callout number 1](../images/zzCallout1.png)|  A partner web (as opposed to a public web) operation cannot be called directly from the browser. It can be included from trigger or operation that is public to the web  
---|---  
![Callout number 2](../images/zzCallout2.png)|  The scope declaration specifies the data required when communicating between the client and the server. In this case, the operation will get any input it needs from the input parameter; it does not need data in the component itself, so no input scope is defined. However, the component does need to be updated with data received from the server as output from this operation. Therefore, an output declaration is included in the scope block.  Data that is included in the output scope is blocked, meaning the user cannot modify it, until the response has been received and the page has been updated by the browser. This prevents the user from entering data that will be overwritten by the response anyway.  
  2. Open the SALESW_ORDERLIST component to add a Details button that calls SALESW_ORDER.showDetails and displays the results.

     1. In the component structure, add a field to entity ORDERS.SALES, rename it to SHOW_DETAILS_BTN, and set the field properties as follows:

Field Property |  Value  
---|---  
Field Name |  SHOW_DETAILS_BTN  
Initial Value |  Details  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
  
     2. In the <Detail> trigger, add the following code.
            
            ; Detail trigger of SHOW_DETAILS_BTN
            ; the trigger must be public web so it can be 
            ; invoked from the browser
            public web   
                         
            scope ; ![Reference to callout number 1](../images/zzCallout1.png)
              ; send input data from brower to server to select correct occurrence:
              input      
              ;output    ; commented out to explore effect of output scope
              ; the trigger activates this operation, so browser must also use its scope: 
              operation SALESW_ORDER.showDetails   ; ![Reference to callout number 2](../images/zzCallout2.png)
            endscope
            
            sleep 500     ; insert a delay to explore the effect of data blocking
            activate "SALESW_ORDER".showDetails(ORDERNUM.ORDERS)
            if ($procerror < 0)                 ; activate itself failed
              webmessage/error "Activate error ($procerror = %%$procerror%%%)"
              ORDER_DETAIL.NONMODEL.SALES = ""  ; hide Details
            elseif ($status < 0)                ; operation contained error (return -1)
              ORDER_DETAIL.NONMODEL.SALES = ""  ; hide Details
            else                                ; all is ok
              ORDER_DETAIL.NONMODEL.SALES = "SALESW_ORDER" ; Show Details
            endif
            return 0

![Callout number 1](../images/zzCallout1.png)|  The scope block declares input scope, meaning that data is sent from browser to the server so that the trigger can determine the occurrence for which the button is pushed.   
---|---  
![Callout number 2](../images/zzCallout2.png)|  The code activates the operation SALESW_ORDER.showDetails, so the data required by that operation must also be included in the scope. For this reason, the scope declaration of this trigger references the scope definition of the showDetails operation.   
     3. In the Layout Editor, insert a new column to the right of the last column. (Choose Table Insert ► Column After  from the context menu.)

     4. Insert the Details field as HTML into the lower cell of the column. (Choose Insert Uniface Object from the context menu.)

![Show Details Button added to layout](../images/layoutShowDetailsBtn.png)

  3. Compile and test the component.

When you click on the Details button of an order, notice that a Processing animation appears. 

When processing is complete, no details are displayed. This is because no output scope is defined in the <Detail> trigger, so the DSP_ORDER_LIST component does not send any updates back to the browser for this trigger. This means that the assignment made to the DspContainer field ORDER_DETAILS was also not sent to the browser. So, although the data of the SALESW_ORDER component is received by the browser, the DspContainer of the SALESW_ORDERLIST does not show it. 

![Tip icon](../images/tip_icon.jpg)Tip: Remember that a DspContainer field is just a field, and the DSP it displays is just field data. 

  4. Add output scope to the <Detail> trigger of SHOW_DETAILS_BTN, then compile and test the component again.

Notice that during processing (enforced by the sleep statement), it is not possible to click other Detail buttons. This is because, with output scope defined, the data is blocked from further user intervention until the response has been received, thereby preventing race conditions. 

When processing is complete, the Details are displayed, because the ORDER_DETAIL field is updated.

![SALESW_ORDERLIST running in browser, with SALESW_ORDER displaying the details of an order selected in the master list.](../images/chromeORDERLIST3.png)

## What to Do Next

The next step is to move the control buttons used to create and store orders from SALESW_ORDER to SALESW_ORDERLIST.

**Previous topic:** [Add a DSP Container to Display the Details Part](tutorialWeb2_addDspContainerForDetails.md "In this step, we will add a DSPContainer field to serve as the detail in the master-detail construction.")

**Next topic:** [Enhance the Master-Detail Functionality](tutorialWeb2_enhanceMasterDetailFunctionality.md "In this step, we move buttons from the Details DSP to the parent DSP.")