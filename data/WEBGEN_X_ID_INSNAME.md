[📋 Table of Contents](../toc.md)

---

# $WEBGEN_X_ID_INSNAME

Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute. 

## Syntax

$WEBGEN_X_ID_INSNAME {=} True | False

## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [WEB]  
Default value: |  false  
Alias: |  [SETTINGS]\$WEBGEN_X_ID_INSNAME (Deprecated)  
  
## Description

By default, webgen does not generate id attributes for the XHTML controls that represent Uniface fields in static server pages. It is possible to change this behavior globally by setting $WEBGEN_X_ID_DEFAULT to true, or locally by adding x-id="1" to the <x-subst type="FieldType">. This causes webgen to generate an id attribute that has the same value as the name attribute. 

You can append the instance name of the USP to the id by setting $WEBGEN_X_ID_INSNAME=True. The resulting id would have the format:

id="{ESequenceNumber.}FieldName.EntityName.ModelName{.OccurrenceNumber}{.InstanceName}"

This is also the format used for value of the for attribute, if x-for="1".

For more information, see [x-id](XSUBST_field_703CC88671479FC2D02D3FF16ECB77B3.html#reference_703CC88671479FC2D02D3FF16ECB77B3__section_9A318D7E3BBB4A63869C799753C9009E).

$WEBGEN_X_ID_INSNAME is ignored if webgen does not generate id attributes in this fashion.

Version |  Change  
---|---  
9.6.03 |  Introduced  
9.7.01 |  Location changed to [WEB] from [SETTINGS].  
The [SETTINGS]. location is deprecated (although still accepted).  
  
**Related Information**  

[$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.")

[$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.")

<x-subst type="WidgetType">