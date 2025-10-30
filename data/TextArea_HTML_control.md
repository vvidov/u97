[📋 Table of Contents](../toc.md)

---

# TextArea

USP widget for displaying and editing a multi-line text field. 

Characteristic |  Description  
---|---  
Name:|  textarea  
XHTML placeholder:|  <x-subst type="textarea"> For more information, see <x-subst type="WidgetType">.  
  
## USP Widget Properties

  * [Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.")exclude the field if it does not need to be sent to the browser.

  * Rowsheight of the field

  * Columnswidth of the field

## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst name="TEXT_AREA.MY_ENTITY.MY_MODEL" type="textarea">
      <textarea name="TEXT_AREA.MY_ENTITY.MY_MODEL"></textarea>
    </x-subst>

**Related Information**  

Text