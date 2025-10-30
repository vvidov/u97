[📋 Table of Contents](../toc.md)

---

# webtrigger

Define a trigger in a DSP that will be executed on the client browser.

In Extended Triggers:

   webtrigger ExtendedTriggerName

   {ScopeBlock}

   {ParamsBlock}

   {JavaScriptBlock}

   end

In Detail trigger:

   webtrigger

   {ScopeBlock}

   {ParamsBlock}

   {JavaScriptBlock}

## Parameters

  * ExtendedTriggerNameextended trigger name. Only extended triggers of DSP widgets are supported.

  * scopeBlockspecifies the data to be included in a DSP request-response exchange. See scope.

  * ParamsBlockdefines the trigger's parameters, if supported by the widget. See params.

  * JavaScriptBlockdefines a block of JavaScript code that conforms to the Uniface's data format. For more information, see [Data Format of External Client-Side Triggers and Operations](Client-SideTriggersAndOperationsDataFormat.md "You can use your preferred JavaScript editor to maintain your JavaScript implementation externally, for example in an external DSP layout or JavaScript files. This enables you to take advantage of JavaScript validation and debugging functionality that is not provided by Uniface. To do so, you need to implement client-side triggers and operations as JavaScript functions and add them as members of a JavaScript object tree.") and [javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.")..

This block is required when maintaining JavaScript in the Development Environment. It can be omitted if the JavaScript definitions are externally defined, for example in an external layout or JavaScript files that are available in the runtime environment. 

## Return Values

Not applicable.

## Use

Use only in the Detail and Extended Triggers of fields in dynamic server pages.

## Description

Use the webtrigger instruction to define a client-side trigger, which is executed in the client browser and implemented as JavaScript. The JavaScript definition can be defined internally using the Proc Editor, or externally in your own DSP layout or JavaScript files. In this case, you can use your own preferred editor.

Parameters for client-side triggers depend on the widget and the trigger. If required, they must be declared in Proc preceding the javascipt instruction. Variables, however, must be declared in JavaScript.

The public web and partner web instructions are not allowed in a webtrigger definition because they are executed asynchronously on the server whereas the webtrigger implementation is executed on the client. 

At runtime, client-side triggers are executed by the browser when the user performs the associated action, for example, clicking a button that invokes the Detail trigger. 

If a webtrigger is defined with the same name as a trigger, the last one defined is the one that is used.

For more information, see [Client-Side Triggers and Operations](ClientSideTriggersAndOperations.md "Client-side triggers and operations are run in the browser on the client and are implemented in JavaScript. They can be used only in dynamic server pages.").

## Compiler Warnings and Errors

During compilation, Uniface issues warnings and errors if the webtrigger and javascript blocks are incomplete, incorrectly defined, or used in the wrong locations. It does not check the JavaScript syntax, although it will issue errors if it encounter Proc code in a JavaScript block. 

Table 1. Compiler Warnings and Errors Number |  Type |  Compiler message  
---|---|---  
1  |  Error  |  WebTrigger only allowed in Extended or Detail trigger   
2  |  Error  |  Missing EndJavaScript   
3  |  Warning  |  JavaScript only allowed in Dynamic Server Page component   
4  |  Error  |  WebTrigger does not require a name in the detail trigger   
5  |  Error  |  Operations or WebOperation only allowed in Operation trigger   
6  |  Error  |  JavaScript tag only allowed in WebOperation or WebTrigger   
7  |  Error  |  WebTrigger only allowed in DSP component   
8  |  Error  |  Proc statement found in WebTrigger or WebOperation   
9  |  Info  |  Skipping WebTrigger TriggerName; it is overlayed   
10  |  Error  |  WebTrigger does not have a name.   
11  |  Error  |  "public web" or "partner web" not expected in WebTrigger or WebOperation   
12  |  Error  |  Found more than one javascript block in module   

     webtrigger OnEdit
    scope
      input  ; Data in this DSP is sent, but not expected to be returned
    endscope
    javascript
      alert("onedit fired.");   // Check whether OnEdit trigger is fired
    endjavascript
    end

Table 2. History Version |  Change  
---|---  
9.5.01 |  Introduced  

**Related Information**  

[Executing Logic in the Browser](ExecutingLogicInBrowser.md "Uniface provides extensive support for executing logic in the browser, making it possible to reduce unnecessary data exchange between the client and the server.")

[Input and Output Scope](InputAndOutputScoping.md "Uniface provides a data scoping mechanism to control the data that is included in the execution of DSP triggers and operations, whether they are executed on the client or on the server. All data is blocked until the result of the trigger or operation is processed by the browser. While blocked, the data cannot be modified by the enduser \(there is no point because it will be overwritten anyway\). Any trigger or operation requests in the queue that use the same data are put on hold until the data is unblocked again.")

[javascript](javascript.md "Define a JavaScript block in a client-side trigger or operation.")

[web](web.md "Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.")

[params](params.md "Define the parameter block for an operation, entry, or global Proc.")