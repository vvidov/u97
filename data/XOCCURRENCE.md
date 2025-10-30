[📋 Table of Contents](../toc.md)

---

# <x-occurrence>

XHTML element that defines the way each occurrence of the specified entity is processed when webgen generates the XHTML document for a static server page. 

<x-occurrence { exclude="0" | "1"}  
                              { max="Max"}  
                              { start="first" | "current"}   
                              { atleastone="0" | "1"}  
                                name="EntityName"> Contents   
</x-occurrence>

## Attributes

  * excludedetermines whether the Contents are generated in the XHTML page sent to the browser. Allowed values are "0" (Contents are generated) or "1" (Contents are excluded and not generated) 

If specified, the exclude specification of the parent <x-entity> or <x-occurrence> is overwritten. (This attribute is for compatibility with server pages created prior to Uniface 9.4.)

  * maxdetermines the maximum number of occurrences to be displayed, where Max is a positive integer. 

  * startdetermines the occurrence where the current entity should begin to retrieve data. Allowed values are: 

    * "first"the server page is generated using the first occurrences returned from the database. 
    * "current"the page is generated using the current occurrence as a starting point.
  * atleastonedetermines whether at least one occurrence of the current entity appears when the server page is run. Allowed values are:

    * "1"at least one empty occurrence is displayed so the user can enter a search profile.
    * "0"the Contents is skipped if there is no current occurrence for that entity.
  * namespecifies the fully-qualified and capitalized name of the entity, for example, MY_ENTITY.MY_MODEL

  * Contents<x-subst> elements that represent the entity fields

## Description

When copying or inserting Uniface entities into a static server pages, you can select Recurrence options that determine the max, start, and atleastone attributes of the <x-occurrence> element..

When the webgen Proc statement encounters an <x-occurrence> element, it locates the specified entity on the current server page. If there is no current occurrence for that entity, the Contents are skipped, unless AtLeastOne="1" is specified. In this case, a single occurrence is included which can be used to enter profile data. Otherwise, the Contents are processed once for each occurrence in the form.

A setocc is performed between two iteration steps to make the next occurrence current. When the iteration has been processed completely, the occurrence that was originally current becomes current again. In other words, the original active path is restored. 

Table 1. Effect of start and max Attributes on Number of Occurrences Displayed start |  max |  Occurrences Displayed   
---|---|---  
current |  absent  |  From the current occurrence to the last occurrence   
current  |  =n |  n occurrences, starting at the current occurrence   
="first" |  absent  |  All occurrences   
="first" |  =n |  First n occurrences   
  
The <x-occurrence> element does not appear in the generated XHTML page. 

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

[webgen](webgen.md "Generate an XHTML document from the layout definition and the component definition of a static server page.")