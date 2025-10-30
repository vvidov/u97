[📋 Table of Contents](../toc.md)

---

# Function

Structure editor function for function button.

Attribute | Value  
---|---  
Physical Property Name| UPNLFUNCTION  
Property Type| single-line string  
Dynamic?| N  
Default value| N/A  
Value | Representation | Description  
---|---|---  
New_Line| New_Line| Creates a new line in the panel. All subsequent functions appear on the new line. Use this to create panels that appear as multiple lines of buttons rather than a single line.  
New_Line| Separator| Inserts a space into the panel. Use this to separate groups of related panel functions.  
OPR| Activate_operation| Operation in the current form. If the form does not contain the named operation the button is disabled.  
 | StructureEditorFunction| Uniface structure editor function. Each structure editor function can only be used once on a particular panel.  
  
## Description

Select the structure editor function, operation, separator or new line. The panel button will display the associated glyph and text.

**Related Information**  

[Panels](PANELS.md "Panels are global objects that contain buttons to execute structure editor functions and operations on the active form. They are typically used to create toolbars for form components, and pop-up menus and floating panels for startup shells.")