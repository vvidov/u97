[📋 Table of Contents](../toc.md)

---

# Working with Links

To work with links, you need to be in the Component Integration Editor. You can use the options on the Link menu to create, resolve, and edit links.

  1. To select a link:

     1. Select the source component in the Access Points tree or the Contents tab.

The Diagram tab shows the selected component and any components it links to. 

     2. In the Diagram, select a link arrow. 

The individual links represented by the arrow are displayed in the Links tab.

  2. To model a link: 

     1. In the Component Integration Editor, select the source component in the Access Points tree or the Contents tab.

     2. Right-click and choose New Link or click  ![New link icon](../images/u7_expnlk.png) from the toolbar. 

     3. Specify a component in the To Component field. 

Create a new component model or implementation if necessary. 

     4. Optionally, specify an operation in the To Operation field.

![Note icon](../images/note_icon.gif)Note: You do not have to specify an operation in a modeled link. To enter an operation later, choose Link ► Specify Operation.

     5. Click OK. The component interaction diagram is refreshed to display the new link.

  3. To resolve a link:

     1. Select a _modeled_ link or _compound link_ and choose Link ► Resolve.

If the source and target components already have one or more resolved links, choose Add Resolved Link.

An activate statement that identifies the target component and operation is copied to the Uniface select buffer. The Edit Triggers: Component form is displayed.

     2. Select a trigger, place the cursor in the entry field at the point where you want to insert the activate statement., and click Paste.

An activate statement is placed in the entry field at the current focus. A parameter list for the target component is also pasted into the trigger.

     3. In the activate statement, replace the <String_KEY_TYPE> and <String_GENERATED_KEY> fields with valid parameter values or variables.

The trigger does not compile unless you substitute the appropriate parameters.

     4. Click OK to leave the Trigger Editor and return to the Component Integration Editor.

  4. To create a semi-resolved link: 

     1.   

     2. Select an _unknown_ link you want to semi-resolve.

     3. RIght-click and choose Semi-Resolve. 

     4. Select a component signature from the list of available signatures.

     5. To add a component signature to the list of target components, click Add and enter the name of the component signature.

     6. If you want to remove a component signature you have already selected, highlight the signature in the component list and click Remove.

     7. When you have made your selection, click OK. 

The link type becomes semi-resolved, and the link is displayed with a yellow arrow in the Diagram tab.

  5. To delete a link: 

     1. In the Diagram tab, select the arrow that links the source component to the target component. All links between these two components now appear in the Links tab.

     2. In the Links tab, select the link and choose Link ► Delete.

**Related Information**  

[Links](Links.md "Links represent the interaction between components. A component has operations that are called by other components, and it in turn calls operations in other components.")