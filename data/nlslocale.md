[📋 Table of Contents](../toc.md)

---

# $nlslocale

Set or return the current locale (language and country), or locale setting. 

$nlslocale= "classic" | "system" | ln_CY

result = $nlslocale

## Arguments

  * classicUniface behavior prior to Uniface 9.4; no locale-based sorting or formating is performed. This is the default.

  * systemsorting and formatting behavior is based on the locale defined for the local (client) system; Windows only

  * ln_CYlocale identifier, in which ln specifies the two-letter language code and CY the two-letter country code as defined by ISO 639; for example, fr_CA for French (Canada) 

## Return Values

Returns the current locale or setting.

## Use

Allowed in all Uniface component types.

## Description

When setting the $nlslocale, you can specify the value as a string, field (or indirect reference to a field), variable, or function that evaluates to a string. 

The value of $nlslocale overrides the value of the $NLS_LOCALE assignment setting. If the NLS locale is set to system or a specific locale, locale-based processing rules are applied, unless they are overridden by one of these other assignment settings, or in Proc. If it is set to classic, Uniface does not apply locale-based processing unless the locale is set in Proc using $nlslocale. 

The default value of the$NLS_CASE, $NLS_FORMAT, and $NLS_SORT_ORDER assignment settings is nlsformat. This means that they use the value set by $NLS_LOCALE to control their specific area of functionality. Thus, setting $nlslocale affects the default way in which data is displayed, sorted, and transformed with case conversion. For more information, see Language and Locale..

You can use $nlslocalelist to get the system locale or a list of locales.

## Example: Effect of Locale on Displayed Date

In the following example, when the user selects a locale in the LOCALES field, the Value Changed trigger assigns this value to the $nlslocale and updates the value of the CURRENTDATE field. 

    ;Value Changed trigger of LOCALES
    $nlslocale = LOCALES
    CURRENTDATE = $datim

With the display format (Field Layout) of CURRENTDATE set to DIS($NLS(FULL, DATE)), the following table shows how the date is displayed for some example locales:

Table 1. Effect of Locale on Displayed DatesLocale Code | Locale | Displayed Data  
---|---|---  
en_US  | English (United States) | Wednesday, December 2, 2009   
en_GB | English (United Kingdom) | Wednesday, 2 December 2009  
fr_CA | French (Canada) | mercredi 2 dcembre 2009  
nl_NL | Dutch (Netherlands) | woensdag 2 december 2009  
ja_JP | Japanese (Japan) | 2009年12月2日水曜日  
bg_BU | Bulgarian (Bulgaria) | 02 декември 2009, сряда  
  
## Example: Setting Locale with Local Browser Setting

When a request is sent to a Uniface Web application from the client browser, the locale of the browser is included in the HTTP headers. This can be useful, for example, if you want to return information in the local language or currency. Use the following Proc construction to extract the browser locale from the request header and use it to set $nlslocale:

     $nlslocate = $item("accept-language", $webinfo("httpRequestHeaders"))

Table 2. History Version |  Change  
---|---  
9.4.01 |  Introduced  

**Related Information**  

Language and Locale

Sorting Based on Locale

Display Formats

Syntax Strings for Pattern Matching

Case Conversion

$NLS_LOCALE