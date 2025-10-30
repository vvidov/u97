[📋 Table of Contents](../toc.md)

---

# OnEdit

The OnEdit extended trigger is fired as soon as a field value is changed as a result of user interaction, such as entering a character, cutting or pasting text, or undo or redo of character entry. 

     trigger OnEdit
    public web
    ;Enter your Proc code here
    
    end ; trigger close

## Parameters

None

## Widgets

  * [EditBox](dsp_editbox.md "The EditBox DSP widget represents a field as a single line text field. It can be used to display and modify data.")

## Description

The OnEdit trigger is executed only in response to client-side interactions, not to field changes caused by the server. It makes it possible to implement responsive functionality in DSPs, such as incremental searching or a progress bar.

![Note icon](../images/note_icon.gif)Note: The OnEdit trigger is not meant for actions such as completing a DB transaction (store, commit). You are advised to implement this type of behavior using a command button to submit such requests.

When implementing the OnEdit trigger, you have to take scoping and blocking into account. If output scope is defined in the scope block, the field is blocked for the duration of the request-response exchange and the field data will be overwritten, potentially losing user input. For this reason, compiler warnings are issued if no scope block is defined (so both input and output scope are assumed), or if output scope is defined in the scope block. For more information, see [Execution of Server-Side Triggers and Operations](DSPRequestResponseCycle.md "In DSPs, triggers and operations that are to be executed on the server are declared with the trigger and operation Proc instructions. When called at runtime, a sequence of events occurs in which the browser sends a request to the server, the server processes the request and generates a response, and the browser processes the response. This is the server request-response exchange.") and [Input and Output Scope](InputAndOutputScoping.md "Uniface provides a data scoping mechanism to control the data that is included in the execution of DSP triggers and operations, whether they are executed on the client or on the server. All data is blocked until the result of the trigger or operation is processed by the browser. While blocked, the data cannot be modified by the enduser \(there is no point because it will be overwritten anyway\). Any trigger or operation requests in the queue that use the same data are put on hold until the data is unblocked again.").

## Incremental Searching

If you want to implement incremental searching, you can use a JavaScript timer to program a delay before data is sent to the server. You also need to keep in mind the following issues:

  * Uniface strips trailing spaces from data sent to the server. If the user searches for a phrase that includes spaces, the response will show no difference between a single word and a word that has a space after it until a character is submitted after the space.

  * If you want to allow wildcards in the search (such as * or ?), the operation invoked by the OnEdit trigger must translate these characters to Uniface profile characters (GOLD *, GOLD ?).

A sample implementation of incremental searching (RiaIncrementalSearch.zip) is available on uniface.info. 

## Browser Limitations

Browser functionality can affect OnEdit trigger behavior. Known issues that can affect the OnEdit trigger are:

  * Drag and drop supportwhen data is dragged into a field, the OnEdit trigger is executed on FireFox but not on Internet Explorer 7.0 (and other browsers). 

  * Field focusafter the OnEdit trigger is executed, the focus should stay in the field being edited. This may fail on unsupported browsers (for example, it fails on Opera). After editing a field (and firing the OnEdit trigger) and tabbing to the next one, the next field should get the focus. This fails on Internet Explorer 7.0, and several unsupported browsers.

For example, a DSP component called SEARCH, has a two fields:

Field |  Widget Type |  Comments  
---|---|---  
SEARCH |  EditBox |  Has OnEdit trigger  
RESULTS |  DspContainer |  Bound to RESULTS_DSP component  
  
The OnEdit trigger of the SEARCH field contains the following code, which activates the getProfile operation of the RESULTS_DSP component. 

     ; Extended Triggers trigger of SEARCH field
    trigger OnEdit
    public web
    scope
       input                                   ;SEARCH field contents sent as input in the request
       operation RESULTS_DSP.getProfile        ;response will be returned by this operation
    endscope
    
    activate "RESULTS_DSP".getProfile (SEARCH) ;call the operation of the contained DSP to retrieve the results
    
    end

After each keystroke, the contents of the SEARCH field are sent to the server as input to the getProfile operation, which returns the data in the response displayed in the RESULTS field.

![Note icon](../images/note_icon.gif)Note: For simplicity, this example does not use the Timer widget, which enables you limit the number of request-response exchanges. In real life, this example would result in too much network traffic and too many web page updates.