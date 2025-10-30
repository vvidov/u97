[📋 Table of Contents](../toc.md)

---

# web

Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.

public | partner web

{Scope Declaration}

## Arguments

  * publicthe trigger or operation can be called by the browser. Data specified in the scope declaration is included in the DSP request-response exchange. 

  * partnerthe trigger or operation can only be called by Uniface and not by the browser. However the data specified in the scope declaration can be included in the DSP request-response exchange of other triggers or operations. 

  * Scope DeclarationFor more information, see [scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange."). 

## Use

Allowed only in DSP components, in the following triggers and operations:

  * Execute trigger

  * Any operation

  * Any field-level trigger that is valid for the assigned widget. For valid triggers, see the specific widget description. 

## Description

Operations that are public web can only have IN parameters. 

Table 1. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

[Widgets: Dynamic Server Pages](dspWidgets_intro.md "Dynamic server page widgets determine the appearance and layout of fields and labels. Uniface provides a pre-defined set of logical widgets.")

[Execution of Server-Side Triggers and Operations](DSPRequestResponseCycle.md "In DSPs, triggers and operations that are to be executed on the server are declared with the trigger and operation Proc instructions. When called at runtime, a sequence of events occurs in which the browser sends a request to the server, the server processes the request and generates a response, and the browser processes the response. This is the server request-response exchange.")

[Input and Output Scope](InputAndOutputScoping.md "Uniface provides a data scoping mechanism to control the data that is included in the execution of DSP triggers and operations, whether they are executed on the client or on the server. All data is blocked until the result of the trigger or operation is processed by the browser. While blocked, the data cannot be modified by the enduser \(there is no point because it will be overwritten anyway\). Any trigger or operation requests in the queue that use the same data are put on hold until the data is unblocked again.")

[scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.")