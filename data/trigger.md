[📋 Table of Contents](../toc.md)

---

# trigger

Define an extended trigger to be executed on the server

trigger ExtendedTriggerName

{VariablesBlock}

{ParamsBlock}

Your Implementation Code

end

## Parameters

  * ExtendedTriggerNameextended trigger name. For more information, see [Triggers: Extended](Extended_triggers_IS.md "Extended triggers are script modules that are executed in response to events associated with a widget. They can be fired as a result of user actions, such as clicking a widget, or they can be invoked by the callfieldtrigger Proc command.")..

  * ParamsBlockdefines the trigger's parameters, if any. For more information, see [params](params.md "Define the parameter block for an operation, entry, or global Proc.")..

  * VariablesBlockdefines the local variables used by the trigger, if any. For more information, see variables..

## Return Values

Not applicable.

## Use

Allowed in form and dynamic server page components.

## Description

Use the trigger statement in the Extended Triggers container of fields with a widget that supports them. In form components, this includes the tree, map, grid, OCX, and drag-and-drop widgets. In DSP components, it includes the EditBox and AttributesOnly widgets. 

To mark the end of the trigger definition, use the end statement.

If a webtrigger is defined with the same name as a trigger, the last one defined is the one that is used.

## Triggers in 

When trigger is used in a DSP:

  * Use the public web statement if you want the trigger to be activated from a DSP, or the partner web statement if the trigger is to be referenced by scope definitions of triggers or other operations that are themselves declared as public or partner web.

  * Use a scope definition to define the data that will be included in the request-response exchange between the client and the server. If omitted, the scope is assumed to be both input and output, meaning that all data in the DSP will be included in both the request and the response.

Activating triggers from the browser initiates a request-response cycle, since triggers can only be executed on the server. To execute a trigger on the browser, it must be defined with the webtrigger command.

**Related Information**  

[Extended Triggers](Extended_triggers_1.md "Extended triggers are Proc modules that are executed in response to calls from a widget when a GUI event takes place. They are available for the drag-and-drop, form container, grid, map, tabex, tree, and OCX container widgets, and for some DSP widgets.")

webtrigger

[web](web.md "Determines whether the trigger or operation in which the web keyword is used can be called from a web browser in a dynamic request-response exchange.")

[scope](scope.md "Declares the scope block, which specifies the data that is to be included in a DSP request-response exchange.")