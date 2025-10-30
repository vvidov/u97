[📋 Table of Contents](../toc.md)

---

# FileUpload

USP widget that enables the user to select a file to be submitted to the server.

Characteristic |  Description  
---|---  
Name:|  FileUpload  
XHTML placeholder:|  <x-subst type="FileUpload"> For more information, see <x-subst type="WidgetType">.  
  
## Widget Properties

  * Excludeexclude the field if it does not need to be sent to the browser.

## Description

When the field definition is copied to the layout, the XHTML source code similar to the following:

    <x-subst name="FILE.MY_ENTITY.MY_MODEL" type="file">
       <input name="FILE.MY_ENTITY.MY_MODEL" size="" maxlength="" value="" type="file">
    </x-subst>