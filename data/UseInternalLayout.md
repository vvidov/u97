[📋 Table of Contents](../toc.md)

---

# Use internal layout storage

Indicate whether to store the server page layout in the Repository, and if so, specify the internal layout editor to use.

Attribute | Value  
---|---  
Property Type| boolean and choice  
Dynamic?| No  
Default value| True  
Representation | Description  
---|---  
Graphical Editor| Use the internal Server Page Layout Editor to maintain the internal layout. Default.   
Source Editor| Use the internal HTML Source Layout Editor to maintain the internal layout. Use this editor if you want to maintain the HTML source formatting.   
  
## Description

When the Use internal layout storage checkbox is selected, the layout is stored internally in the Repository and the choice of editors is enabled. 

If the checkbox is cleared, the server page layout is stored externally as an .hts file, and the choice of internal editors is disabled. 

For internally-stored layouts, you can choose to edit the server page layout using the graphical editor (default) or a simple source editor: 

  * [Server Page Layout Editor](Server_Page_Layout_Editor_1.md "The Server Page Layout Editor is an integrated Web page editor that enables you to define the layout of server pages. It has its own menu bar, toolbars, views, and much other functionality, and supports binding and navigating to Uniface component entities and fields.")a richly-featured editor that includes both WYSIWYG and source editing, and tools for editing style sheets, properties, and tables. In this editor, the HTML in the Source edit mode is generated, so changes you make to the formatting of the HTML code, such as spacing, line breaks, indents, and so on, are not maintained.

  * [HTML Source Editor](HTMLSourceEditor.md "The HTML Source Editor is a simple text editor for maintaining the layout of server page components. It enables you to directly edit the HTML code, preserving spaces, indents, line breaks, and formatting. It is intended for developers with expertise in HTML coding.")a simple text editor that enables you to directly control the HTML code, including spacing and formatting. HTML tags and properties, including Uniface-specific XHTML tags are highlighted, but no additional functionality is provided. Use this editor only if it important for you to maintain full control over HTML code.