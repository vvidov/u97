[📋 Table of Contents](../toc.md)

---

# Tags

Tags are shortcuts to Proc modules. In the Trigger Editor and Component Editor, the Tags pane lists the tags available in the current trigger. Operations, extended triggers, and entries are automatically tagged, but you can also add manual tags. 

Double-click a tag to navigate to it. 

The tags display the inheritance status of the Proc code in the operations and extended triggers. 

Table 1. Tags  Icon |  Meaning |  Meaning  
---|---|---  
![Standard tag](../images/u7_tagstd.gif) |  Entry, Operation, and Extended Trigger Tags  |  Marks the beginning of an entry, operation, or extended trigger.   
![Manual tag](../images/u7_tagper.gif) |  Manual Tag |  Manually-added tag.  
![Tag for modified Proc](../images/u7_tagstd.gif) |  Modification Tag  |  The trigger has been modified in the current session.  Inserted only if the Tag Proc after Modification Proc Editor preference is selected. This can be used to maintain a record of all modified triggers in the current session.   
![Tag for compilation error](../images/u7_tagerr.gif) |  Compilation Tags  |  The Proc module contains an error that contains an error. Inserted after compilation by Uniface.  The syntax is automatically checked, either upon leaving a field or upon saving the component, depending on the Proc Editor preferences.   
![Find tag](../images/u7_tagfin.gif) |  Find Tag |  The Proc module contains a search string specified in a search profile. To search in triggers, choose File ► Find in Triggers. In the Component Editor the search is performed throughout the selected component. In the Component Integration Editor, the search is performed throughout a subsystem or the Repository.   
  
The tags are stored in the navigation history. When a component is selected from the navigation history, its associated tags are restored and displayed in the tag tree. 

Table 2. Tags Menu Item  |  Description   
---|---  
Add Manual Tag |  Tag the current trigger  
Follow Tag |  Select the tagged trigger to edit its proc code.   
Delete Manual Tag |  Delete the selected manual tag.   
Clear Manual Tags |  Clear all manually defined tags.   
  
## How to

Double-click a tag to navigate to the beginning of the associated Proc module