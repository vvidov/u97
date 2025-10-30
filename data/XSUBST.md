[📋 Table of Contents](../toc.md)

---

# <x-subst>

The <x-subst> element is a placeholder for an HTML element that will be generated in the HTML for a static server page (USP). It determines the location, type, and attributes of the HTML element that will be substituted. 

<x-subst type="Type" name="Name" {TypeAttributes}> Content </x-subst>

Example:   
  <x-subst type="submit" name="BTN_SAVE.ENTITY_A.MODEL">  
  <input name="BTN_SAVE.ENTITY_A.MODEL" type="submit" />  
</x-subst>

## Arguments

  * typethe type of the substitution; allowed values for Type are:

    * WidgetTypesubstitute a USP widget of the indicated type for the field that is bound to the element by the name. For more information, see <x-subst type="WidgetType">.

    * fieldcheckinsert the content required for browser-side syntax checking. This is required when <x-option <x-option fieldcheck="true"> is present in the layout. For more information, see [<x-option>](XOPTION.md "Uniface-specific XHTML tag that enables or disables a specific type of substitution tag \(<x-subst>\) for the whole static server page.").

    * functionsubstitute a supported Proc function, as specified by the name. The supported functions are $urd_formtitle, $putmess, and $text. For more information, see <x-subst type="function">.

    * inclFileinsert the contents of an HTML or JavaScript file in the generated HTML. For more information, see <x-subst type="inclFile">.

  * namename of the object to be used in the substitution; valid values depend on the type

  * TypeAttributesoptional properties that will cause additional HTML attributes to be added to the generated element. For more information, see <x-subst type="WidgetType"> and [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.").

  * ContentHTML that does not contain the opening or closing <x-subst> tags.

## Description

Most <x-subst> tags are automatically created in the HTML layout of a USP when you copy the component data structure to the layout. Others are provided in the header of the default USP layout to substitute the component title or provide browser-side syntax checking. You can further customize the generated HTML by adding your own <x-subst> tags.

The webgen statement uses the <x-subst> tag to determine where dynamic content must be substituted when HTML output is generated. This includes fields, labels, functions, additional files, and field syntax checking elements. 

**Subtopics**

  * <x-subst type="WidgetType">  
XHTML placeholder for the USP widget and field data that will be generated in the HTML sent to the browser.
  * <x-subst type="function">  
XHTML placeholder that is replaced by the value of the specified function; one of $usp_formtitle, $putmess, or $text.
  * <x-subst type="inclFile">  
XHTML placeholder that is replaced by the contents of a specified HTML or JavaScript file.

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

[Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md "The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")