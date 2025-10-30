[📋 Table of Contents](../toc.md)

---

# Uniface 9.1: Changes in Initialization Settings

A number of changes have been made to initialization settings.

Table 1. New, Changed, and Obsolete Initialization SettingsSetting | Description  
---|---  
[HtmlHelp](HTMLHELP.md "For applications deployed on Windows, specifies whether the native online help is HTML-based or WinHelp.") | The native online help for a Uniface application that is deployed on Microsoft Windows can be HTML-based help or WinHelp. If the setting is not present, the default value is TRUE.   
[Registry_Style](REGISTRYSTYLE.md "Controls the position of logical printers in the Microsoft Windows registry.") | The value BY_INI is no longer supported.   
AutoImeClose | Obsolete in Uniface 9  
  
## Widgets

To make Uniface behavior more standards compliant, the default widget definitions for the following widgets now include the setting dimmedBackColor = 0ff. This results in the text of inactive fields being set to gray by Microsoft Windows, but Uniface does not change the background color, as was the case in Uniface 8. 

  * ColorBox 

  * ColorList

  * Combobox

  * DropDownList

  * EditBox

  * ListBox

  * NoEditBox

  * SpinButton

  * RichEditBox

If you prefer the background color to be changed as well, change the value of these properties in usys.ini.

**Related Information**  

Uniface 9.5: Changes in Initialization Settings