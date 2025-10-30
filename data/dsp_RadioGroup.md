[📋 Table of Contents](../toc.md)

---

# RadioGroup

The RadioGroup DSP widget represents a field as vertical or horizontal group of radio buttons.

Attribute  |  Value  
---|---  
Logical Widget Name  |  RadioGroup  
Physical Widget Name |  htmlradiogroup(style:display=inline-block)  
Standard Triggers |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")executed on double-click  
Extended Triggers |  OnBlur OnChange OnSyntaxError OnSyntaxErrorResolved  
  
## Description

A radio group is a field that is displayed as a group of two or more mutually exclusive options. An option can be selected by an associated radio button. Selecting one option disables all other options. 

You can attribute any value you like to the options in a radio group. In the Value and Representation properties, you can define the real (database or otherwise) value for each option, and the representation text displayed on the screen. 

The maximum number of buttons in a radio group widget depends on the ValRep for that widget. 

## Widget Properties

The RadioGroup widget supports the HTML 5 attributes and CSS3 style properties. For more information, see [Widget Properties for Dynamic Server Pages](dspWidgetProperties.md "DSP widget properties control the appearance of the Entity, Occurrence, and Field objects in the browser. Most are style-related properties that are converted to HTML attributes.").

Table 9. Uniface Properties Logical Property |  Physical Property |  Description  
---|---|---  
Text Position |  align |  [Alignment](align_Alignment.md "Specify the alignment of the radio group options.")  
Background Color |  backcolor |  [Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.")  
Columns |  columns |  [Number of Columns](Columns_NumberOfColumns.md "Number of columns used to display the options in the radio group.")  
Foreground Color |  forecolor |  Foreground Color  
Rows |  rows |  Number of Rows  
Vertical Order |  verticalorder |  Vertical Order  
|  class: ClassName |  [class:ClassName](dsp_class.md "The name of a class to be added to \(or removed from\) the list of classes specified by the class attribute of a bound HTML element at runtime.")  

**Related Information**  

ValRep Lists for Widgets