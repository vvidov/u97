[📋 Table of Contents](../toc.md)

---

# Uniface XHTML Elements for Static Server Pages

Uniface-specific XHTML elements are used in the layout of static server pages (USPs). The act as placeholders for entities, occurrences, fields, and labels and provide processing instructions for generating the runtime XHTML. At run time, these tags are replaced by XHTML code and controls containing the actual data.

The XHTML elements are inserted into the USP layout when you copy the component structure to the layout. You can edit these tags to add additional XHTML attributes that may be desired.

At runtime, the webgen statement parses the USP layout. Using the current component definitions, it generates the XHTML document that is displayed the browser. 

**Subtopics**

  * <x-entity>  
Uniface-specific XHTML tag that defines the location and presentation format of an entity in the layout of a static server page.
  * <x-occurrence>  
XHTML element that defines the way each occurrence of the specified entity is processed when webgen generates the XHTML document for a static server page. 
  * <x-option>  
Uniface-specific XHTML tag that enables or disables a specific type of substitution tag (<x-subst>) for the whole static server page. 
  * <x-subst>  
The <x-subst> element is a placeholder for an HTML element that will be generated in the HTML for a static server page (USP). It determines the location, type, and attributes of the HTML element that will be substituted. 

**Related Information**  

[Static Server Pages](Server_Pages.md "Static Server Page components define the user interface of web application pages that must be processed as complete pages.")

[Layout of Static Server Pages](HTML_Source_Editor.md "Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance.")

[Insert Uniface Objects in the Server Page Layout](InsertUnifaceObjectsInLayout.md "When creating the layout, elements in the layout must be bound to the component data structure as defined in the Component Editor. You can do this by copying the Uniface objects and inserting them into the layout as HTML elements.")

webgen