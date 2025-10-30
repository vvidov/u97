[📋 Table of Contents](../toc.md)

---

# Text

USP widget for a displaying and editing a single-line text field.

Characteristic |  Description  
---|---  
Name:|  text  
XHTML placeholder:|  <x-subst type="text"> For more information, see <x-subst type="WidgetType">.  
  
## USP Widget Properties

  * [Exclude](LD_FLDS_EXCLUDE.md "Exclude the field or entity if it does not need to be sent to the browser.")exclude the field if it does not need to be sent to the browser.

  * Sizesize of the field, in characters

## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst size="40" name="FLD.MY_ENTITY.MY_MODEL" type="text">
    <input name="FLD.MY_ENTITY.MY_MODEL" maxlength="40" value="" type="text">
    </x-subst>

**Related Information**  

[TextArea](TextArea_HTML_control.md "USP widget for displaying and editing a multi-line text field.")