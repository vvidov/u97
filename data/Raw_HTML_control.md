[📋 Table of Contents](../toc.md)

---

# Raw HTML

USP widget for defining HTML elements such as frames and paragraphs, and to define dynamic behavior in scripting. 

Characteristic |  Description  
---|---  
Name:|  Raw HTML  
XHTML placeholder:|  <x-subst type="html"> For more information, see <x-subst type="WidgetType">.  
  
## USP Widget Properties

  * [Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.")

## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst name="RAWHTML.MY_ENTITY.MY_MODEL" type="html">
    <frame src="myframe1.html">
    <frame src="myframe2.html">
    </x-subst>