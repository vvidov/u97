[📋 Table of Contents](../toc.md)

---

# Select Watches

Select fields, variables, and Proc functions to add to the Watches pane. 

The list of Selectable Watches is determine by the Scope and Function fields. 

Once the form has been started, it can be refreshed (via the Refresh command button) only if the Debugger is again in control. Watches are set for all of the selected items, unless they already exist in the Watches pane of the Debugger. 

## Buttons

Icon | Action | Description  
---|---|---  
![Graphical content.](../images/selectAllWatches.gif) |  Select all items | Selects all items in Selectable Watches  
![Graphical content.](../images/deselectAllWatches.gif) |  Deselect all items | Clears all items in Selectable Watches  
![Graphical content.](../images/addWatches.gif) |  Add watch(es) | Adds all selected items in the Selectable Watches to the Watches pane of the Debugger.  You can add watches even if the Debugger is not in control, but the values of the added watches are not evaluated until control returns to the Debugger.   
![Graphical content.](../images/refreshContext.gif) |  Refresh context | Refreshes the contents of Selectable Watches to the current context of the running application or component, for instance, after returning from an activated component.   
  
## Fields

  * [Scope](Scope.md "The scope of items available to watchapplication, component, entity, or field.")

  * [Functions](Functions.md "Categories \(Proc functions, fields, or variables\) appropriate to the selected Scope.")

  * [Selectable Watches](Selectable_Watches.md "A list of items that can be added to the Watches pane of the Uniface Debugger. The listed items match the Scope and Functions.")

## How to

Working with Watches

**Subtopics**

  * [Scope](Scope.md)  
The scope of items available to watchapplication, component, entity, or field. 
  * [Functions](Functions.md)  
Categories (Proc functions, fields, or variables) appropriate to the selected Scope. 
  * [Selectable Watches](Selectable_Watches.md)  
A list of items that can be added to the Watches pane of the Uniface Debugger. The listed items match the Scope and Functions. 

**Related Information**  

[Watches](Debugger_watches.md "Watches are designated fields, variables, expressions, and functions that are continuously monitored while the application or component is debugged.")