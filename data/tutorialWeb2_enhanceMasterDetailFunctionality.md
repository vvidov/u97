[📋 Table of Contents](../toc.md)

---

# Enhance the Master-Detail Functionality

In this step, we move buttons from the Details DSP to the parent DSP.

To allow users to create and save new orders from the SALESW_ORDERLIST, create additional buttons. Although it is possible for the user to save orders using the Save button in SALESW_ORDER, it is not typical behavior for web applications. Instead, New and Save buttons will be added in the SALESW_ORDERLIST.

Remove the Store, Clear, and Retrieve buttons from the SALESW_ORDER, implementing the functionality they provide in operations instead of Detail triggers. This makes it possible for them to be called by the New and Save buttons in the SALESW_ORDERLIST.

To prevent users from using the SALESW_ORDER component independently of the master list, we need to make some changes in the location and implementation of functionality for creating and storing orders.

The entity and occurrence buttons in the SALESW_ORDER already contain the code needed for creating, editing, and storing ORDERS and ORDERLINES, but because it is concentrated in Detail triggers, it is not accessible to the other components, such as the SALESW_ORDERLIST. Instead, we need to create operations that provide the same functionality.

  1. Comment out the sleep 500 command from the Detail trigger of the SHOW_DETAILS_BTN. 

![Comment out the sleep 500 command](../images/removeSleepCommand.png)

  2. In the SALESW_ORDER component, create an operation called clearOrder that can be called when creating a new ORDERS occurrence, or prior to a retrieve. 
         
         operation clearOrder
         partner web ; ![Reference to callout number 1](../images/zzCallout1.png)
         scope
           output
         endscope
         
         clear/e "ORDERS"
         if ($status < 0)
           webmessage/error "Clear failed ($status = %%$status%%%)"
           return -1   ; ![Reference to callout number 2](../images/zzCallout2.png) ;inform the calling process that the action failed 
         endif
         return 0
         end; clearOrder

This Proc is almost the same as code in the CLEAR_BTN <Detail> trigger, but has the following differences: 

![Callout number 1](../images/zzCallout1.png)|  partner web instead of public web. The operation cannot be called directly from the browser, although it can be called from triggers and operations. This helps to protect the application from hackers.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  return -1 as been added. For error handling, always have the operation return -1 in case of error, so that the calling process knows that the activate failed.   
  3. In the SALESW_ORDER component, create an operation called storeOrder that can be called when storing ORDERs and ORDERLINEs.
         
         operation storeOrder
         partner web    ; ![Reference to callout number 1](../images/zzCallout1.png)
           store/e "<$entname>"
           if ($status < 0)
             webmessage/error "Store failed ($status = %%$status%%%)"
             rollback
             return -1          ;inform the calling process in case of error
           elseif ($status = 1)
             webmessage/info "No modifications"
             return 0          ;inform the calling process in case of error
           else
             commit
             if ($status < 0)
               webmessage/error "Commit failed ($status = %%$status%%%)"
               rollback
               return -1  ; ![Reference to callout number 2](../images/zzCallout2.png)      ;inform the calling process in case of error
             else
               return 0   ; ![Reference to callout number 3](../images/zzCallout3.png)     
             endif
           endif
           return 0
         end; storeOrder

This code is similar to the SAVE_BTN <Detail> trigger, with the following exceptions:

![Callout number 1](../images/zzCallout1.png)|  partner web instead of public web  
---|---  
![Callout number 2](../images/zzCallout2.png)|  return -1 for error handling.  
![Callout number 3](../images/zzCallout3.png)|  The webmessage for "Store Succeeded" has been removed so messages are displayed only if an error has occurred.   
  
![Note icon](../images/note_icon.gif)Note: This operation does not specify a scope block, so the default is usedboth input and output scope are assumed.

  4. In the SALESW_ORDER, modify the DEL_ORDER_BTN so that it calls the storeOrder operation instead of the the Store button <Detail> trigger, and synchronizes the data in the master part of the page (SALESW_ORDERLIST). 
         
         ; Detail trigger of DEL_ORDER_BTN
         ; Remove current occurrence
         public web
         scope 
           input     ; send input data from brower to server to select correct occurrence
           output    ; server will send data to browser
           operation SALESW_ORDERLIST.refreshPage ; include scope of operation on other DSP
         endscope
         
         remocc "ORDERS", 0  
         
         activate "SALESW_ORDER".storeOrder()
         if ($procerror < 0)    ; activate failed
             ; Fatal error, so show message
             webmessage/error "Activate error ($procerror = %%$procerror%%%)" 
         endif
         
         activate "SALESW_ORDERLIST".refreshPage()  ; ![Reference to callout number 1](../images/zzCallout1.png)
         if ($procerror < 0) 
             webmessage/error "Activate error ($procerror = %%$procerror%%%)"
         endif
         return 0

![Callout number 1](../images/zzCallout1.png)|  Thus far, the master part of the page (SALESW_ORDERLIST) has activated operations on the detail part (SALESW_ORDER). This is the first case where the detail part is calling an operation on the master.  ![Note icon](../images/note_icon.gif)Note: The DSPs in a web application form a collection of component instances, each of which can activate operations and triggers on another.   
---|---  
  5. Delete the CLEAR_BTN, SAVE_BTN, and RETRIEVE_BTN buttons from the layout of SALESW_ORDER.

For a more attractive layout, also delete the cell that contained the buttons in the layout. 

  6. Open SALESW_ORDERLIST and add a refreshPage operation to the component Operations trigger.

This operation will be called by the <Detail> trigger of DEL_ORDER_BTN on the SALESW_ORDER component.
         
         ; Operations trigger of SALESW_ORDERLIST
         operation refreshPage
         partner web
         scope
            output                  ; server sends update to browser
         endscope
         
         retrieve/e "ORDERS.SALES"   ; retrieve
          if ($status < 0)          ; if error, inform user and calling process
             webmessage/error "Retrieve failed ($status = %%$status%%%)"
             return -1
          else
             ORDER_DETAIL.NONMODEL.SALES = ""
             return 0
          endif
         return 0
         end ; refreshPage

  7. In the SALESW_ORDERLIST, add a button to create a new order.

When clicked, this button displays an empty SALESW_ORDER so that you can enter new order data.

     1. Create a new field for the entity ORDERS.SALES called NEW_ORDER_BTN, and set the properties as follows:

Field Property |  Value  
---|---  
Field Name |  NEW_ORDER_BTN  
Initial Value |  New Order  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
  
     2. Enter the following code in the <Detail> trigger:
            
            ; Detail trigger of NEW_ORDER_BTN 
            public web
            scope
              input
              output
              operation SALESW_ORDER.clearOrder
            endscope
              activate "SALESW_ORDER".clearOrder()
              if ($procerror < 0)                   ; activate itself failed
                ; Fatal error, just show it
                webmessage/error "Activate error ($procerror = %%$procerror%%%)"
              elseif ($status < 0)                  ; operation contained error (return -1)
                ORDER_DETAIL.NONMODEL.SALES = ""    ; hide Details
              else                                  ; all is ok
                ORDER_DETAIL.NONMODEL.SALES = "SALESW_ORDER"   ; Show Details
              endif
              return 0
            end

![Note icon](../images/note_icon.gif)Note: You might expect that the input scope is not required, but if it is omitted, _nothing_ is sent to the server as input, including the retrieve instruction (in the Execute trigger), so the data returned in the output contains no ORDER occurrences in the SALESW_ORDERLIST.

  8. In the SALESW_ORDERLIST, add a button to store data.

     1. Create a new field in entity ORDERS.SALES called SAVE_BTN, and set the properties as follows:

Field Property |  Value  
---|---  
Field Name |  SAVE_BTN  
Initial Value |  Save Order  
Characteristics |  Control  
Widget Type |  CommandButton  
Interface |  C8  
  
     2. Enter the following code in the <Detail> trigger:
    
    ; Detail trigger of SAVE_ORDER_BTN
    public web
    scope
      input
      output
      operation SALESW_ORDER.storeOrder
    endscope
      activate "SALESW_ORDER".storeOrder()
      if ($procerror < 0)       ; activate itself failed
        ; Fatal error, so inform user
        webmessage/error "Activate error ($procerror = %%$procerror%%%)"
      elseif ($status < 0)      ; operation contained error (return -1)
        webmessage/error "Operation error ($status = %%$status%%%)"
        ; allow the end user to correct the mistake and try again
        ; so so do nothing
      else                      ; all is ok
        ; refresh ORDERS to synchronize Master with Detail
        clear/e "ORDERS"
        retrieve/e "ORDERS"
      endif
      return 0
    end

This code calls the SALESW_ORDER's storeOrder operation to save data. The clear and retrieve statements ensure that the data in the SALESW_ORDERLIST is synchronized with the data in the SALESW_ORDER.

  9. Copy the new buttons as HTML to the layout, positioning them between the ORDERS table and the DspContainer field.

![Layout of SALESW_ORDERLIST with extra fields representing New and Save buttons](../images/layoutOrderButtons.png)

  10. Compile both DSPs, then test SALESW_ORDERLIST.

     1. Click the New button to display an empty SALESW_ORDER.

![SALESW_ORDERLIST component showing newly-created blank order.](../images/chromeORDERLIST4.png)

     2. Add some data (at least an order number) then click Save.

The results should be correctly stored, and the master part of the page updated.

This concludes the tutorial. 

## What to Do Next

To continue learning about using DSPs to create rich, interactive web applications, see the tutorial Tutorial: Enhancing the Web Application: Executing Logic in Browser.

**Previous topic:** Edit DSPs to Display Details