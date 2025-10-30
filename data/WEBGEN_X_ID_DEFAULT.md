[📋 Table of Contents](../toc.md)

---

# $WEBGEN_X_ID_DEFAULT

Determines the default value of the x-id placeholder attribute for fields in static server pages. 

## Syntax

$WEBGEN_X_ID_DEFAULT {=} True | False

## Values

  * Truewebgen generates an id attribute based on the name attribute of the field. 

This is equivalent to adding x-id="1" to each <xsubst type="FieldType"> tag in USP layouts.

  * Falsewebgen does not generate an id attribute with the same value as the name attribute. 

This is equivalent to adding x-id="0" to each <xsubst type="FieldType"> tag for fields in the USP layout.

## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [WEB]  
Default value: |  false  
  
## Description

By default, webgen does not generate id attributes for the XHTML controls that represent Uniface fields in static server pages. It is possible to change this behavior globally by setting $WEBGEN_X_ID_DEFAULT to true, or locally by adding x-id="1" to the <x-subst type="FieldType"> .

You can add the instance name of the USP to the id by setting $WEBGEN_X_ID_INSNAME.

For more information, see [x-id](XSUBST_field_703CC88671479FC2D02D3FF16ECB77B3.html#reference_703CC88671479FC2D02D3FF16ECB77B3__section_9A318D7E3BBB4A63869C799753C9009E).

## Example: Generating id Attributes by Default

     [WEB]
    $WEBGEN_X_ID_DEFAULT = True  ; cause webgen to generate id attributes for fields
    $WEBGEN_X_ID_INSNAME = True  ; cause webgen to append the USP instance name to the id attribute

Version |  Change  
---|---  
9.6.03 |  Introduced  
9.7.01 |  Location changed to [WEB] from [SETTINGS].  
The [SETTINGS]. location is deprecated (although still accepted).  
  
**Related Information**  

webgen

$WEBGEN_X_ID_INSNAME

<x-subst type="WidgetType">