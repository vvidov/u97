[📋 Table of Contents](../toc.md)

---

# Active Path

The active path is the path to the data on which all your processing takes place, and where all the rules of that processing are applied. When the active path changes, the appropriate validation triggers are activated. 

An active path comprises one or more nodes. A node on the active path can be either an occurrence of an entity, or a field. 

The active path is the path from the top left corner of the outermost entity in the component to the currently active node in that component. This node must be either a field or an occurrence of a specific entity, otherwise there is no active path. 

An active node is the node at the end of the active path to which your node-level processing can be applied. Any processing at entity level or field level is only carried out on the active node at the end of the active path. 

For example, an active field is the field to which data modifications are applied when the end user starts editing. Generally, this is where your cursor is. That field is the active node at the end of the path. 

An occurrence is active if it is a node on the active path. (In desktop applications, its Occurrence Gets Focus trigger must have been activated.) The occurrence stays active until the active path changes, so that the node is no longer part of the active path. 

## Notation

This documentation uses the following notation when describing the active path: 

A n {/B n} {/C n} {/F x} 

where: 

  * A n is the nth occurrence of the first entity (A) in the active path 

  * B n is the nth occurrence of the second entity (B) in the active path 

  * C n is the nth occurrence of the third entity (C) in the active path 

  * F x is the active field at the end of the active path 

An active path always contains at least a particular occurrence of a particular entity. The elements shown in {braces} are possible extensions of that minimum path. There can only be one field in the active path. If there is a field in the active path, it can only be used at the end of the active path. 

## Example: Following the Active Path 

For example, in the following illustration, the cursor is positioned in the dark field. The active path is A 1 /B 2 /C 2 /F2. The active node at the end of the path is the field F2.

Figure 1. Cursor location and the nodes on the active path  
![Graphical content.](../images/ActivePath.png)

The potential set of nodes and paths can be far larger. For example, the following illustration illustrates the active path for the previous situation, but every field and occurrence represents a potential end point for the active path. The active path always starts with the component. 

Figure 2. Active path  
![Graphical content.](../images/ActivePath_Path.png)

If the user moves the cursor to the previous field using the ^PREV function, the active node at the end of the path is switched from F2 to F1. The rest of the active path remains the same. Any outstanding processing (such as data validation checks) for nodes on the unchanged part of the active path (A1, B2, and C2) would not be activated, because they are all still active.

If the user tried to go to the previous occurrence with the ^PREV_OCC function , it would mean the previous occurrence of C, and not of B or A. The cursor is in an occurrence of C, so the processing applies to entity C, and not to B or A.