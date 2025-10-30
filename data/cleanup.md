[📋 Table of Contents](../toc.md)

---

#  Cleanup

Defines the component behavior when a component instance is removed.

operation Cleanup

Your code here ...

{end}

## Return Values

The return values of Cleanup have no effect on further processing. 

## Use

All components.

## Description

The Cleanup operation can only be implemented in the Operations trigger of a component. 

If defined, the Cleaup operation is automatically executed as the instance is removed, which can occurr in the following circumstances:

  * When a component instance is removed explicitly with deleteinstance. 

  * When a component instance is automatically removed by the successful completion of an Accept or Quit operation in a form activated by an edit statement without switches in the Execute trigger. (This occurs because there is an implicit exit after the edit in the Execute trigger.) 

![Note icon](../images/note_icon.gif)Note: Completion of an ACCEPT or QUIT operation does _not_ remove the form instance if it was activated by edit/modal, edit/nonmodal, or show (in an operation). Only the visual representation of the form is removed. 

  * When an exit is encountered in an operation. 

  * When an exit is encountered in the parent component. In this case, the Cleanup operation of all child components is activated. 

  * When the Cleanup operation is explicitly referenced in an activate statement. 

Because the instance being deleted no longer exists at this point, the Cleanup operation should not perform any action that involves its own instance. For example, it should not use deleteinstance on the instance or activate for an operation contained in the instance. 

**Related Information**  

Operations