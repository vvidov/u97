[📋 Table of Contents](../toc.md)

---

# Attached Component Instances

Uniface uses a two-phase close mechanism for attached component instances. 

Component instances are said to be _attached_ to the calling component instances when they are created using the /attached switch with the newinstance command, or when the Modality & Attachment widget property is set to Non-Modal, Attached. 

Attached component instances are deleted in a two-phase process when the calling component exits: 

  1. Before any instances are deleted, all instances must agree to the close request. Proc code in the Quit or Accept trigger of every instance determines whether the instance agrees to the close request. 

  2. After all instances have returned 0 in $status while processing the Accept or Quit trigger, the instances are closed by deleting them one by one.

The two-phase close mechanism is available for both Accept and Quit actions. It is started when the Quit or Accept operation is called, or the Quit or Accept trigger is fired, of a form instance that has attached child instances.

Depending on the original request (Accept or Quit), the Accept or Quit operation or trigger of all involved instances is fired, starting with the child instances and then from the bottom up to the instance that originated the close request. (The operation and trigger for each action can be considered the same.)

If one of the involved instances leaves the Accept or Quit trigger with a negative value in $status (for example, -1), it indicates that it does not agree, and the close sequence is canceled without closing any of the involved instances, even if some instances have already agreed to the close request. 

During the second phase, no Quit or Accept triggers are fired anymore. If defined, the cleanup operation of every instance being deleted is fired.

The two-phase close is especially useful when using the tab widget. By definition, tab forms are attached to a parent form containing the tab widget. For example, the following tabbed dialog box consists of a form component instance containing the tab widget, and 7 attached tab component instances. 

![Graphical content.](../images/tabWidgetExample.gif)

The two-phase close ensures that all attached tab instances are allowed to be closed before proceeding to delete instances. All the tab form instances are deleted before the parent form. For example, you can add Proc to the Quit trigger to remind the user of unsaved data.

**Related Information**  

Tab

newinstance

[Accept](Accept.md "Proc code for handling the processing that should occur during an Accept request.")

Quit