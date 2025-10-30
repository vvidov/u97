[📋 Table of Contents](../toc.md)

---

# Server Pages

Server page components provide the user interface for Web applications. They only allow functionality that supports Web pages, providing all component and HTML properties that are not determined by the browser.

Server page definitions consist of a component structure and a separate web layout. The component structure defines the data content of the page. The web layout determines the arrangement and order of fields, the type of controls used to display and update the data, and the general look and feel of the page. The component structure and layout are bound together at runtime to generate the web page that is sent to the browser. 

Uniface provides two component types for server pages. 

  * Dynamic server pagessupport incremental page updates, so that only data is updated instead of the whole page. They also support a more extensive and flexible set of widgets than the basic HTML controls used in static server pages. The compiled file has the extension .dsp.

  * Static server pagesthe entire page must be regenerated and reloaded each time new or modified data is submitted. While it is possible to make static pages more dynamic by adding your own JavaScripting, it does not provide 'out-of-the-box' support, which the dynamic server page does. Compiling the server page definition creates a deployable file with the extension .usp. Until Uniface 9.4, static server pages were the only server page components Uniface provided.

The layout definition can also be stored as one or more separate files with an .hts extension.

Because Web applications are stateless, Uniface provides special triggers to maintain user context. 

**Subtopics**

  * [Differences Between Static and Dynamic Server Pages](differencesBetweenIAandRIAApplications.md)  

  * Presentation-Logic Split for Server Pages  
The data structure and layout definitions of all server pages are defined and stored separately. 
  * [Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md)  
Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.
  * [Constructing Server Pages](constructingServerPages.md)  
Constructing server pages is an iterative process in which you define the data that the component will access, the layout and appearance of the web page, and its behavior in response to user actions.

**Related Information**  

Presentation-Logic Split for Server Pages

[Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md "Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.")

Static Server Pages

[Dynamic Server Pages](DynamicServerPages.md "Dynamic Server Pages\(DSP\) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps.")