[📋 Table of Contents](../toc.md)

---

# Trigger List

This window displays a list of triggers for the object selected in the Structure window.

Trigger icons indicate which triggers contain Proc code and whether that Proc code is inherited or overwritten.

Icon | Description  
---|---  
![Graphical content.](../images/u7_trgstd1.gif) | Trigger contains code and does not inherit.   
![Graphical content.](../images/u7_trgemp1.gif) | Trigger is empty  
![Graphical content.](../images/u7_trgcon1.gif) |  Trigger contains code defined in the model. Changes made in the application model are inherited by the component trigger.  If a trigger is cleared, it automatically inherits Proc code from the parent in the application model.  Place a semicolon in the trigger if you do not want Proc code to be inherited from the application model. In this case, the implicit behavior of the trigger is adopted. For example, an empty Exec trigger performs an implicit Edit statement.   
![Graphical content.](../images/u7_trgcom1.gif) |  Trigger contains code defined in the component. Changes made in the application model are not inherited by the trigger.   
  
Table 1. Trigger List Menu Items . 

Menu items are available from the Edit menu and pop-up menu. Some item are also vailable from the tool bar.

Item  | Tool Bar Icon |  Description   
---|---|---  
Sort Triggers  |  |  Sort triggers by name or by type (based on the trigger icons). Click the header of the Trigger List to reverse the sort order.   
Add Manual Tag  | ![Graphical content.](../images/addManualTag.gif) |  Mark a trigger for later reference.   
Clear Manual Tags  |  |  Clear all manually defined tags.   
Delete Manual Tag  |  |  Delete the selected manual tag.   
Restore Model Definition  |  | Restore the entity and field definitions from the application model if they have been changed in the component editor.  
Restore Template Definition  |  |  Restore definitions from the component template if they have been changed in the component editor. Applicable only for components that are based on a component template.  
Insert Operation  |  | Insert the operation header at the cursor location in the Proc editor.  This is applicable if a modeled component is created in the Component Integration Editor or Signature Editor, before it is implemented in the component editor.   
Insert All Operations  |  | Insert all modeled operations at the cursor location in the Proc editor. Operations in the Accept, Quit and Exec trigger are not included.  This is applicable if a modeled component is created in the Component Integration Editor or Signature Editor, before it is implemented in the component editor.   
Check Syntax  | ![Graphical content.](../images/checkSyntaxModified.gif) | Check the Proc syntax in all modified triggers. Triggers that contain errors are tagged and placed in the Tag Tree. Double-click the tagged trigger to edit it.