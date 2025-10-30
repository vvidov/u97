[📋 Table of Contents](../toc.md)

---

# Implementing External Client-Side Triggers and Operations

You can create your own JavaScript definitions using your preferred editor. However, the operations or triggers must be made available in the runtime component.

  1. In the Development Environment:

     1. Edit the Operations trigger of a DSP component and use the weboperation Proc instruction to declare client-side operations.

     2. Edit the Detail or Extended Trigger field-level and use the webtrigger statement to declare client-side triggers. 

  2. If required, define a scope and params block.
         
         weboperation Refresh
         scope
         	input
          output
         endscope
         
         end; weboperation Refresh 

  3. Create the JavaScript implementations of the operations and triggers, either in the DSP layout or in a .js file that has the same name (in lowercase) as the DSP.

The JavaScript definitions must conform to the [Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md "You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree.") and they must be added as members to the uf_clientside object.

For example, in the DSP layout, you can use the <script> tag to add the following JavaScript definitions
         
         var uf_clientside = uf_clientside || {};
         
         uf_clientside.MUSICLIST = { 
            "refresh" : function() {
                alert("Refresh of " + this.getName() + " called." );
            },
            "ITEMID.ITEMS.MUSICSHOP" :{
         					 "detail": function(){
                  alert("Detail trigger of field " + this.getName() + " invoked.");
              }
            }
         };

  4. If your JavaScript has dependencies on the Uniface JavaScript (and CSS), you can control the point at which the Uniface JavaScript is loaded by inserting a placeholder, <\--UNIFACEJS-->.

For more information, see Controlling the Load Order of JavaScript and CSS.

**Subtopics**

  * [Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md)  
You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree. 

**Related Information**  

[Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.")

[Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md "You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree.")