[📋 Table of Contents](../toc.md)

---

# Hyperlink

The hyperlink widget activates the Detail trigger for the corresponding field. 

Characteristic |  Description  
---|---  
Logical Widget Name: |  Hyperlink  
Physical Widget Default Definition:  |  uhyperlink(font=HyperLabel;transparency=on)  
Standard Triggers: |  [Detail (Field)](Detail_field_level.md "Location for reacting to ^DETAIL structure editor function, field level.")  
Extended Triggers: |  None  
Supported in Grid? |  No  
  
## Description

A hyperlink is a display-only control that you activate by clicking. In this respect, it behaves like a command button, so it is a handy replacement for a command button where you want a modern look and feel or where space on a form is limited. Unlike a command button, the hyperlink widget can contain only string data, as in a Web browser hyperlink. 

The hand cursor appears as soon the pointer is above the hyperlink widget text. It is restricted to the text as in a web browser. The focus rectangle is not visible when the Transparency property is set.

You can give the hyperlink widget the same appearance as an HTML hyperlink in a Web browser by using the font and color properties of the widget. The visual appearance of the basic hyperlink widget is shown in the following illustration. This form displays two hyperlink widgets. The first hyperlink is transparent (Transparency is set to True), whereas the second hyperlink is not transparent, but has a focus rectangle around it as a result of tabbing through the fields on the form. The focus rectangle is not visible when the Transparency property is set to True. The hand cursor appears as soon as the pointer is above the hyperlink widget text. 

Figure 1. Form with hyperlink widgets  
![Graphical content.](../images/hyperlink2.gif)

## Activating Triggers 

The hyperlink widget is for display only, so triggers associated with data modification are never fired. You can, however, use all other field-level triggers as you wish. Typically, you might use the field-level Detail trigger to activate another component or spawn a Web browser with a URL, for example: 

     spawn "C:\Program Files\Internet Explorer\Iexplore.exe 

You can set the Hyperlink property to False to disable the Detail trigger functionality and the hand cursor. This is useful for creating what appears to be a transparent, dynamic label at run time. To set this property, click More in Define Hyperlink Properties dialog box, or specify the default setting for the uhyperlink widget in the application's .ini file.

## Widget Properties

Table 1. Hyperlink Widget Properties Property  |  Physical name  |  Dynamic   
---|---|---  
[Background Color](BACKCOLOR_BackgroundColor.md "The Background Color \(BackColor\) property determines the color to use as the background of the object.") |  BackColor |  Yes   
[Foreground Color](FORECOLOR_ForegroundColor.md "The Foreground Color \(ForeColor\) property specifies the color to use as the foreground \(usually the text color\).") |  ForeColor |  Yes   
[Horizontal Alignment](HALIGN_HorizontalAlignment.md "The Horizontal Alignment \(Halign\) property determines the how the text or image is aligned in the widget, entity, or window.") |  Halign |  Yes   
[Hyperlink](Hyperlink.md "Specify the hyperlink behavior.") |  Hyperlink |  Yes  
Label Font |  LabelFont |  Yes   
Transparency |  Transparency |  Yes  
Vertical Alignment |  Valign |  Yes   
[Widget Font](FONT_WidgetFont.md "The Widget Font \(Font\) property determines the font used to display the text in this widget.") |  Font |  Yes   
|  PopupRect |  Yes