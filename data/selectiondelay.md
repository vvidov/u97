[📋 Table of Contents](../toc.md)

---

# selectiondelay

Enables (or disables) a delay of 200 milliseconds before firing the Value Changed trigger in the Tree widget, when using keyboard navigation.

Attribute |  Value  
---|---  
Physical Property Name| selectiondelay  
Property Type| boolean  
Dynamic?| Yes  
Default value| True  
  
## Description

When set to true, the Tree widget fires the Value Changed trigger when a node has been selected for more than 200 milliseconds. When using the keyboard to navigate through the tree items, it ensures that the trigger is not fired before the user has really selected an item. This behavior is similar to the Windows Explorer tree view.

In some circumstances, such as data entry via a tree view, the delay may be undesirable. In this case, you can turn the delay off by setting the selectiondelay property. 

When set to false, the Tree widget fires the Value Changed trigger for every node it selects.

To set this property in the Development Environment, click More in the Tree widget's properties dialog. You can also set it in the .ini file or in Proc.

     ;usys.ini
    [widgets]
    MyTree=utree(selectiondelay=false)

## Applies To

Tree