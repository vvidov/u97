[📋 Table of Contents](../toc.md)

---

# Define OnChange Triggers for UNIT_PRICE and QUANTITY

In this step, we will define OnChange web triggers for the UNIT_PRICE and QUANTITY fields of the ORDERLINE entity. In this way, the calculations for the line and order totals can occur in the browser instead of the server.

## Before You Begin

Before starting this step, you must have completed the tutorials [Tutorial: Developing a Web Application](tutorialWeb1_Intro.md "In this tutorial, you will build a web application using dynamic server pages. The application enables you to create, retrieve and update sales orders and their order lines in a web environment.") and [Tutorial: Enhancing the Web Application: Master-Detail Web Pages](tutorialWeb2_ScopingIntro.md "In this tutorial, we enhance the web application to create a master-detail construction. It demonstrates the use of the DspContainer widget to embed multiple DSP components, the scope Proc declaration to control the data that is sent to and from the server, and the concept of data blocking while waiting for client-server communication to complete."). 

The SALESW_ORDER component provides functionality for recalculating line and order totals every time an order is saved. The code to calculate this is in the Pre Save Occurrence trigger of the entity, so the calculations are performed on the server, and only when data is saved. All the data to do this is already available in the client, so performing these calculations in the browser makes more sense.

  1. In the Uniface Development Environment, open the SALESW_ORDER component.

  2. Define an OnChange web trigger for the field QUANTITY.ORDERLINE.

The OnChange trigger is fired when the user leaves the field,

     1. In the Extended Triggers container, add the following code:
            
            ; Extended Triggers container of QUANTITY.ORDERLINE
            webtrigger OnChange  ; trigger will be executed in the browser
             javascript          ; implementation code is JavaScript
             // ;everything inside this block must be JavaScript, including comments
             endjavascript
            end; onchange

This code is Proc and is recognized by the Uniface compiler as such. 

        * webtriggerdefines the trigger as a client-side trigger that will be executed in the browser

        * javascript/endjavascriptdeclares that everything within this block is JavaScript, not Proc.

There is no public web statement because, by definition, web triggers are executed by the browser.

     2. Add the following JavaScript code between the javascript and endjavascript keywords:
            
               // ; declare variables in JavaScript, not Proc ![Reference to callout number 1](../images/zzCallout1.png)
               var fld1, fld2, total, occ; 
            
               // ; Use Uniface JavaScript API to address Uniface objects
               // ; 'this' is always the current object--here, it is a field
               // ; use methods of the object get field value and parent occurrence object
               fld1 = this.getValue();  //![Reference to callout number 2](../images/zzCallout2.png)
               occ = this.getParent();  //![Reference to callout number 3](../images/zzCallout3.png)
            
               // ; using the occurrence object, get the value of another field in the occurrence
               fld2 = occ.getField("UNIT_PRICE").getValue();
            
               // ; calculate the line total
               total = Number(fld1) * Number(fld2);
            
               // ; set the value of the LINE_TOTAL field
               occ.getField("LINE_TOTAL").setValue(String(total));

![Callout number 1](../images/zzCallout1.png)|  Code highlighting is currently not available for JavaScript. Proc keywords and syntax are highlighted wherever they occur, so Javascript code that matches a Proc keyword is highlighted, even though it is not Proc. For example, the semi-colon in a javascript block is highlighted as a comment because it is part of Proc, but the double-slash (// ) that denotes a JavaScript comment is not.  
---|---  
![Callout number 2](../images/zzCallout2.png)|  getParent, getField, and getValue are JavaScript functions provided by the Uniface JavaScript API. The API provides JavaScript objects representing Uniface objects. These objects conform to the following hierarchical structure:
            
            Uniface
             Instance 
               Entity
                Occurrence
                 Field  
  
![Callout number 3](../images/zzCallout3.png)|  Each object has functions that you can use to manipulate it and access other objects. To access one object from another, you need to know where it is in relation to the current object, and use the methods on the current object to get to the other object. The current object is always this.  For example, since we are editing the OnChange trigger of a field, the current object is the field. It's parent is the occurrence, so to get the value of another field of the same occurrence you first get the occurrence:
            
            var occ;
            occ = this.getParent()

And then get the value of UNIT_PRICE:
            
            fld2 = occ.getField("UNIT_PRICE").getValue();  
  
For more information, see [APIs: JavaScript](javaScriptApi.md "The Uniface JavaScript APIs are object-oriented programming interfaces that make it possible to execute code of dynamic server ages in the browser, without round-trip processing to the server.").

![Note icon](../images/note_icon.gif)Note:  Some terms in the JavaScript code (such as String) are highlighted because they are Proc keywords, not because of their meaning in JavaScript. 

![Tip icon](../images/tip_icon.jpg)Tip: Uniface does not validate JavaScript, so you will have to compile and test the component to see if the JavaScript compiles correctly. To debug JavaScript code, you can use the debugging tools provided by the browser. For example, in Firefox, you can use Firebug. In Chrome, you can use Developer Tools.

  3. Change the widget type of the TOTAL.ORDER and LINE_TOTAL.ORDERLINE fields to StaticText_updatable.

![Graphical content.](../images/totalProperties.png)

A normal StaticText widget is for display purposes only and cannot be edited by the user because its field syntax is set to NED (non-editable) and NPR (no prompt). The JavaScript API can change the value displayed in the browser, but the changed value cannot be sent to the server. 

The StaticText_updatable widget has its field syntax set to NPR, so it can be updated by JavaScript but not changed by the user.

  4. In the Extended Triggers container of the UNIT_PRICE field, add the following code to define an OnChange trigger:

         ; Extended Triggers container of UNIT_PRICE.ORDERLINE
         webtrigger OnChange      ; trigger will be executed in the browser
          javascript              ; implementation code is JavaScript
            // ; declare variables in JavaScript, not Proc
            var fld1, fld2, total, occ; 
         
            // ; Use Uniface JavaScript API to address Uniface objects
            // ; get field value and parent occurrence object
            fld1 = this.getValue();
            occ = this.getParent();
         
            //; using the occurrence object, get the value of another field in the occurrence
            fld2 = occ.getField("QUANTITY").getValue();
         
            //; calculate the line total
            total = Number(fld1) * Number(fld2);
         
            //; set the value of the LINE_TOTAL field
            occ.getField("LINE_TOTAL").setValue(String(total));
            
          endjavascript
         end; onchange

This is the same code as is used for the QUANTITY field; only the fld2 assignment is different.

  5. Compile the SALESW_ORDER component and then test SALESW_ORDERLIST (the main component).

Each time you change the value of the Unit Price or Quantity field, notice that the value of Line Total changes.

If you enter numbers with decimals, you may notice that some totals are subject to rounding errors. 

![Graphical content.](../images/errorRounding.png)

This is a common problem with computer calculations, automatically corrected by Uniface and other software programs. However, in JavaScript, we must fix it ourselves by defining our own JavaScript function.

**Next topic:** [Add a User-Defined JavaScript Function](tutorialWeb3_AddUserDefineJavaScript.md "In this step, we add a JavaScript function to correct rounding errors that can occur in computer calculations.")