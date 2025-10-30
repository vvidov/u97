[📋 Table of Contents](../toc.md)

---

# weboperation

Define an operation that will be executed on the client browser. 

weboperation OperationName

{ScopeBlock}

{ParamsBlock}

{JavaScriptBlock}

end

## Parameters

  * OperationNameliteral name of the operation; maximum length of 32 bytes. The characters can be letters (A-Z), digits (0-9), and underscores (_), and must begin with a letter (A-Z). 

  * ScopeBlockspecifies the data to be included in a DSP request-response exchange. See scope.

  * ParamsBlockdefines the operation's parameters. For more information, see [params](params.md "Define the parameter block for an operation, entry, or global Proc.")..

  * JavaScriptBlockdefines a block of JavaScript code that conforms to the [Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md "You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree."). For more information, see [javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.")..

This block is required when maintaining JavaScript in the Development Environment. It can be omitted if the JavaScript definitions are externally defined, for example in an external layout or JavaScript files that are available in the runtime environment. 

## Return Values

None

## Use

Only for use in dynamic server pages.

## Description

Use the weboperation instruction to define a client-side operation. Client-side operations are executed in the client browser and can only be implemented as JavaScript. The JavaScript code must be entered between the javascript and endjavascript keywords. The JavaScript code can be defined internally using the Proc Editor, or externally in your own DSP layout or JavaScript files. In this case, you can use your own preferred editor.

Parameters for client-side operations are optional and must be declared in Proc preceding the javascipt instruction. Variables, however, must be declared in JavaScript.

Client-side operations can be activated from the server using the webactivate Proc command, or invoked from the browser using the activate JavaScript function on a uniface.instance object.

If an operation is defined with the same name as the weboperation, the last one defined is the one that is used.

For more information, see [Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.").

     weboperation Alert 
    scope		
     input
     output
     operation INST1.someOper 
    endscope
    
    javascript  ; part of Proc code so Proc comment can follow
      Alert("THIS IS JAVASCRIPT CODING"); /* JavaScriptCode and so javaScript syntax */
    endjavascript  ; part of Proc code so Proc comment can follow
    end 

Table 1. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

[Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.")

[Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md "You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree.")

[javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.")

[webactivate](webactivate.md "Sends an instruction to the browser to invoke an operation.")

[createInstance](jsUniface_createInstance.md "Asynchronously creates a DSP component instance and executes the specified operation \(if any\).")