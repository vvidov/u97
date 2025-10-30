[📋 Table of Contents](../toc.md)

---

# AttributesOnly

The AttributesOnly DSP widget represents an abstract field to which any HTML element can be bound, making it possible to manipulate its attributes using $fieldproperties. 

Attribute  |  Value  
---|---  
Logical Widget Name  |  AttributesOnly  
Physical Widget Name |  genericHTML  
Standard Triggers |   
Extended Triggers |  OnBlur, OnChange, OnClick, OnDblClick, OnFocus, OnKeyPress  
  
## Description

The AttributesOnly widget is not intended for displaying or changing the value of a field. It is used only as a mechanism for controlling the appearance, layout, and behavior of XHTML elements in Proc. You can use $fieldproperties to set the values of attributes.

This widget also supports a number of extended triggers to control browser behavior, such as OnDoubleClick, OnFocus, and OnKeyPress. Although it may seem counter-intuitive to have client-side events handled by triggers (which are processed on the server), it provides a mechanism for making the user interface more flexible and dynamic.

You can use the AttributesOnly widget to implement tabs for web page navigation, or to change the position and appearance of an individual widget, or to control the appearance of the whole web page or web page section.

## Binding HTML to an AttributesOnly Widget

To bind an HTML element to an AttributesOnly field: 

  1. Create a non-database field and select AttributesOnly as the Widget Type.

  2. In the Layout Editor, select the element that you want to manipulate (such as <div>, <table>, or any other element). 

  3. Choose Edit ► Bind to Uniface object from the Layout Editor menu, then select the AttributesOnly field.

## Widget Properties

The AttributesOnly widget supports the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

**Related Information**  

[Dynamically Change HTML Attributes in Proc](ChangeHTMLAttributesInProc.md "You can use the AttributesOnly widget in dynamic server pages to manipulate HTML in Proc.")