[📋 Table of Contents](../toc.md)

---

# $WEBGEN_X_FOR_DEFAULT

Determines the default value of the x-for placeholder attribute for attached labels in static server pages. 

## Syntax

$WEBGEN_X_FOR_DEFAULT {=} True | False

## Values

  * Truewebgen generates a for attribute for each attached label. It has the same value as the field's name attribute.

This is equivalent to adding x-for="1" to each <xsubst type="label"> tag in USP layouts.

  * Falsewebgen does not generate an id attribute with the same value as the name attribute. 

This is equivalent to adding x-for="0" to each <xsubst type="label"> tag for fields in the USP layout.

## Defaults

Assignment file: |  Any application assignment file  
---|---  
Section: |  [WEB]  
Default value: |  false  
  
## Description

By default, webgen does not generate for attributes for attached labels in static server pages. It is possible to change this behavior globally by setting $WEBGEN_X_FOR_DEFAULT to true, or locally by adding x-for="1" to the <x-subst type="label">.

For more information, see [x-for](XSUBST_field_703CC88671479FC2D02D3FF16ECB77B3.html#reference_703CC88671479FC2D02D3FF16ECB77B3__section_2069052A9B1543718312D9F35A5097B0).

## Example: Generating for Attributes by Default

     [WEB]
    $WEBGEN_X_ID_DEFAULT = True  ; cause webgen to generate 'id' attributes for fields
    $WEBGEN_X_ID_INSNAME = True  ; cause webgen to append the USP instance name to the id attribute
    $WEBGEN_X_FOR_DEFAULT = True ; cause webgen to generate 'for' attribute for attached labels

Version |  Change  
---|---  
9.6.03 |  Introduced  
9.7.01 |  Location changed to [WEB] from [SETTINGS].  
The [SETTINGS]. location is deprecated (although still accepted).  
  
**Related Information**  

<x-subst type="WidgetType">