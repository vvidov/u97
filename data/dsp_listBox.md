[📋 Table of Contents](../toc.md)

---

# ListBox

The ListBox DSP widget represents a field as as a permanently open list of possible values, of which one or more can be selected. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  ListBox  
Physical Widget Name |  htmlselect(html:size=3)  
Standard Triggers |   
Extended Triggers |  OnBlur OnChange OnSyntaxError OnSyntaxErrorResolved  
  
## Description

A list box is a field that is displayed as a permanently open list. The user can select one or more of the items in the list. If there are more items in the list than can be visible at the same time, Uniface adds a scroll bar on the right-hand side of the list box. 

The user cannot add new items to the list. Entering a character in the field starts a speed search for an item that starts with the same letter as the user entered; that is, Uniface scrolls the list to the next item that starts with that letter. 

The user can select more than one value only if the field contains subfields, and these are enabled by the syntax model; otherwise, choosing one value from the list implies that all other values in the list have not been chosen. 

## Widget Properties

The DropdownList widget supports HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

**Related Information**  

ValRep Lists for Widgets