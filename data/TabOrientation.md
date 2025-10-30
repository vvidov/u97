[📋 Table of Contents](../toc.md)

---

# Tab Orientation

The Tab Orientation widget property specifies the orientation of the tab strip.

Attribute |  Value  
---|---  
Physical Property Name| TabOrientation  
Property Label| Tab Orientation  
Property Type| String  
Dynamic?| Yes  
Default value|  Horizontal  
Values |  Description  
---|---  
Horizontal|  Tab strip is displayed horizontally.   
Accordion|  Tab strip is displayed as a vertical stack, with the contained form displayed immediately below the selected tab.  
Stack|  Tab strip is displayed as a vertical stack, with the contained form displayed above or below the stack (depending on the Tab Position property).  
  
## Example: Accordion Tabs

When Tab Orientation is set to Accordion, the resulting tab widget displays the contained form below the selected tab; in the following illustration case, it is the Component Editor tab. (In this example, the Tab Height has also been set to 3 characters.)

Figure 1. Accordion Tabs  
![Accordion tabs](../images/tabaccordion.png)

## Example: Stacked Tabs

By default, a tab stack is displayed above the contained form. It can often be preferable to position it below the form because it focuses more attention on the form content than the tabs themselves.

The following Proc code sets the Tab Orientation to stack, the  Tab Position to bottom, and the Tab Height to 3 (characters).

     vProperties = "" ; string variable to contain the widget properties
    putitem/id vProperties,"taborientation","stack"
    putitem/id vProperties,"tabpos","bottom"
    putitem/id vProperties,"tabheight","3"
    $fieldproperties(TABFIELD) = vProperties

In the following illustration, the Presentation tab is selected.

Figure 2. Stacked Tabs  
![Stacked tabs](../images/tabstack_bottom.png)

## Applies To

[TabEx](TabEx.md "The TabEx widget is a container for non-modal forms that overlay each other as they are made active. Each contained form is represented as a tab. The TabEx widget is highly customizable, allowing extensive control over the appearance and behavior of the tabs.")

**Related Information**  

Tab Position