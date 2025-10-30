[📋 Table of Contents](../toc.md)

---

# Defining Components in the Component Integration Editor

You can model both Uniface and non-Uniface components in the Component Integration Editor. 

  1. To create a new component:

     1. Choose Component ► New. 

     2. Enter a name and a description for the new component.

     3. Select the implementations you want for the new component. If you do not want to specify an implementation type at this stage, select Modeled Component.

     4. If you choose Uniface as an implementation type, select the appropriate component type. The default Uniface implementation is a form.

![Note icon](../images/note_icon.gif)Note: Defining a new link also enables you to define a new component. 

  2. To edit a component:

     1. Select the component you want to edit.

     2. Choose Component ► Edit. 

For Uniface components, the appropriate component editor is started. For non-Uniface components, the Signature Editor is started.

     3. To exit the component editor and return to the Component Integration Editor, choose File ► Close. Click Save to save your changes.

To see your changes in the Component Integration Editor, choose Component ► Compile.

It is recommended that you do not open a second component while in the component editor, because the second component is not compiled. Therefore, any links to the second component are not updated.