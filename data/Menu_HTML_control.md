[📋 Table of Contents](../toc.md)

---

# Menu

USP widget that displays the field as a drop-down list of possible values, of which one or more can be selected. 

Characteristic |  Description  
---|---  
Name:|  menu  
XHTML placeholder:|  <x-subst type="select"> For more information, see <x-subst type="WidgetType">.  
 |    
  
## HTML Control Properties

Table 1. USP Widget Properties Property |  Description  
---|---  
Value/Representation |  Specify the values and their representations of the items in the widget ![Note icon](../images/note_icon.gif)Note:  The format of the values in the ValRep must be same as the display format of the field.  
[Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.") |  Do not load the field in the server page if it does not need to be sent to the browser.   
  
## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst size="1" name="MENU.MY_ENTITY.MY_MODEL" type="select">
      <select name="MENU.MY_ENTITY.MY_MODEL" size="1">
      <option value="0">Planned</option>
      <option value="1">In progress</option>
      <option value="2">In testing</option>
      <option value="3">Completed</option>
      </select>
    </x-subst>

The list and menu USP widgets differ in that the size of the list control is greater than 1 and the size of the menu control is equal to 1.

**Related Information**  

[List](List_HTML_control.md "USP widget that displays the field as a list of possible values, of which one or more can be selected.")