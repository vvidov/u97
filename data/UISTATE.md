[📋 Table of Contents](../toc.md)

---

# UIState 

Control whether keyboard accelerators and focus are displayed in selected widgets under Microsoft Windows.

UIState=Value

## Arguments

  * 0no behavior changed. Use MS Windows system configuration. (default)

  * 1keyboard accelerators are always displayed. 

  * 2focus indicators are always displayed. 

  * 3both keyboard accelerators and focus indicators are always displayed. 

Default value:  |  0  
---|---  
File section: |  [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")  
  
## Description

On Windows platforms since Windows 2000, the standard behavior is to show no focus indicator on checkboxes or radio groups, nor to underline the keyboard accelerator in menus until you press the `[Alt]` key.

To underline the keyboard accelerator in all Windows applications, go to Control Panel ► Ease of Access Center ► Make the keyboard easier to use  and select Underline keyboard keyboard shortcuts and access keys. 

To change this behavior only in Uniface applications, use the UIState setting. 

For example, if you want to have the focus indicator on the checkbox and the radiogroup widget, configure below in your .ini file. 

     [UPI]
    uistate=3

**Related Information**  

[Check Box](Check_box.md "The check box widget enables the user to select one of two or three previously defined values.")

[Radio Group](Radio_group.md "The radio group widget is displayed as a set of mutually exclusive choices, each of which is displayed as a radio button.")