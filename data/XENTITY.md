[📋 Table of Contents](../toc.md)

---

# <x-entity>

Uniface-specific XHTML tag that defines the location and presentation format of an entity in the layout of a static server page.

<x-entity {exclude="0" | "1"} name="EntityName"> Contents </x-entity>

## Arguments

  * excludefor compatibility with server pages created prior to Uniface 9.4. Determines whether the webgen Proc statement should generate the Contents in the XHTML page sent to the browser. If specified, it overwrites the exclude specification in the parent <x-entity> or <x-occurrence>. The allowed values are "0" (Contents are generated) or "1" (Contents are not generated).

  * _EntityName_ fully qualified and capitalized name of an entity, for example, MY_ENTITY.MY_MODEL

  * _Contents_ one of the following: 

    * Standard XHTML 

    * <x-subst> tags 

    * one <x-occurrence> tag, defining iteration properties for the entity 

    * <x-entity> tags for all inner entities painted on a server page

## Description

When copying or inserting Uniface objects into the server page layout, Uniface generates <x-entity> tags for every entity you select. If you select the component and set the Document Style option to Data entry, it is automatically inserted inside a <form> element so that the data can be submitted. 

If you insert an entity outside a <form> tag, the data is displayed but it cannot be submitted.

If the entity does not need to be sent to a browser, do not insert it in the server page. Alternatively, set the exclude attribute on the <x-entity> element to "1", for example: 

     <x-entity exclude="1" name="MY_ENTITY.MY_MODEL">

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")