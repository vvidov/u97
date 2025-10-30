[📋 Table of Contents](../toc.md)

---

# <x-option>

Uniface-specific XHTML tag that enables or disables a specific type of substitution tag (<x-subst>) for the whole static server page. 

<x-option SubstitutionType="true" | "false">

Example: <x-option fieldcheck="true" />

## Arguments

  * SubstitutionTypesupported value of the type attribute of a <x-subst> tag. For more information, see <x-subst>.

  * BooleanUniface Boolean value, that is, TRUE or FALSE (or their equivalents). 

## Description

The <x-option> tag modifies the behavior of webgen, and so affects the entire web page. 

By default, all types of substitution tags (<x-subst>) in the server page are enabled. You can use the <option> tag to disable a specific type of substitution, but this will then be applied to all substitutions of the same type. It is not possible to disable a substitution type at one point in server page and then enable it at a later point.

For example, if your server page includes several substitution tags to include files (<x-subst type="inclFile" name="..\js\myjs1.js">), setting <x-option inclFile="false"> will mean that none of your files will be included in the resulting HTML.

## Browser Syntax Checking

The default layout for static server pages contains an <x-option fieldcheck="true"> tag and several <x-option fieldcheck="true"> tags that insert functionality for browser-side syntax checking. By default, this code is commented out, but you can remove the comment tags to enable syntax checking in the browser. 

    <x-option fieldcheck="true">
    <x-subst type="fieldcheck" name="javascript"></x-subst>  
    <x-subst type="fieldcheck" name="errormessages"></x-subst> 
    <x-subst type="fieldcheck" name="applet"></x-subst> 

**Related Information**  

[Syntax Checking in Web Applications](Syntax_Checking.md "Uniface always validates data before storing it to ensure that it conforms with field syntax definitions and other validation rules. However, it is also possible to have the browser check some field syntax definitions so that the user gets immediate feedback on possible data entry errors.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")