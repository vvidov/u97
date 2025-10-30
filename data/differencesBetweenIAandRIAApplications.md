[📋 Table of Contents](../toc.md)

---

# Differences Between Static and Dynamic Server Pages

Table 1. Differences Between Static and Dynamic Server Pages Issue  |  DSP |  USP |  Notes  
---|---|---|---  
Component type |  Dynamic Server Pages |  Static Server Pages |    
Page Updating |  Both full page and incremental |  Full page |    
Communication |  Asynchronous, using Ajax |  Synchronous, using form submit |    
Layout |  Well-formatted XHTML |  Proprietary XHTML  |  For both USP and DSP, the layout can be maintained with internal editor or any XHTML-compliant editor. It is also possible to store the layout in files per web page.   
Binding |  Standard XHTML tags using id attribute |  Proprietary tags using XHTML name attribute |  Entities and fields in the application model must be bound to elements in the server page. For more information, see [Binding Web Layout to Component Structure](BindingWebLayoutToComponentStructure.md "Binding refers to the way in which layout elements are connected to data structures and triggers in the component structure.")..  
Widgets  |  Rich set of Javascript-based widgets |  Limited set of controls  |  For more information, see Widgets for Dynamic Server Pages and Widgets for Static Server Pages.  
Dynamic widget properties |  Supported |  Not supported |    
Interactive Triggers |  All widgets have an OnChange extended trigger, and some have a Detail trigger |  No interactive triggers, except Detail for Button control. |    
Syntax checking |  Done in the browser using JavaScript  |  Done in the browser by an applet |  For more information, see Syntax Checking in Web Applications.  
JavaScript |  Requires JavaScript |  JavaScript not required, although it can be used |  JavaScript is used in USPs for browser-side field syntax checking, but it is possible to run a USP without this.  
Proc |  Web and DSP-specific Proc |  Web-specific Proc |  For more information, see Proc for Static Server Pages.  
Error handling |  Must be programmed |  Must be programmed |  For more information, see Error Triggers in Web Applications..