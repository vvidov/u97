[📋 Table of Contents](../toc.md)

---

# Static Server Pages

Static Server Page components define the user interface of web application pages that must be processed as complete pages. 

The static server page has the following characteristics: 

  * Full page updating at runtime. (Incremental updating is not supported. )

  * Support for HTTP requests, so they can be used to support file downloads.

  * Proprietary XHTML tags represent Uniface data structures in the layout.

  * Widgets are implemented as HTML controls.

  * The only interactive trigger is the Detail trigger on the Button widget.

  * Syntax checking is performed in the browser by a Java applet.

A static server page definition consists of a component definition and the layout definition. Compiling the server page creates a deployable file with the extension .usp. During deployment, the .usp file is used to generate an XHTML page that is sent to the browser. 

You can use external layout definitions to deploy the web application, in which case the layout definition must be saved as a .hts file with the same name as the server page. During deployment, both the .usp file and the .hts file are used to generate the XHTML page. To use external layout definitions, you must use the assignment setting $SEARCH_SKELETON.You can also use multiple layout definition files for generating the XHTML page for the browser.

**Subtopics**

  * [Widgets for Static Server Pages](HTML_Controls.md)  
Widgets for static server pages (USPs) are Uniface-supported HTML controls that determine how data is represented in the web page. 
  * [Layout of Static Server Pages](HTML_Source_Editor.md)  
Static server page layouts are XHTML-based and include Uniface-specific tags to define the component data structure, as well as standard XHTML for defining the layout and appearance. 
  * [Proc for Static Server Pages](Proc_Instructions_in_Web_Application.md)  
Several Proc instructions are specific to web applications, and some other Proc instructions behave differently in web applications or are inapplicable.
  * Triggers in Static Server Pages  
Most triggers in static server pages (USPs) are non-interactive triggers that are fired in response to system events. Only the field-level Detail trigger for a Button widget is interactive and is fired in response to a user action. 
  * [Constructing Static Server Pages](Constructing_Server_Pages.md)  

  * [Programming in Static Server Pages](Coding_in_Web_Application.md)  

  * Syntax Checking in Static Server Pages  
Uniface always performs server-side syntax checks when data in a static server page (USP) is submitted, but it is possible to enable browser-side syntax checking for some field syntax definitions.
  * [Customizing the XHTML Generated for USPs](CustomizingXHTMLGeneratedForUSPs.md)  
The webgen command generates the XHTML document that is displayed in the browser in response to request for a static server page. You can influence the XHTML that it generates by manually editing the server page layout, and by editing settings in the application assignment file.

**Related Information**  

[$SEARCH_SKELETON](SEARCH_SKELETON.md "Specify the order of searching for layout definitions of server pages.")