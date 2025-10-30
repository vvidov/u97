[📋 Table of Contents](../toc.md)

---

# XSLT Workbench

Use the XSLT Workbench to create and test XSLT stylesheets.

When using menu commands to save, close or open files, the menu command applies to the pane that currently has focus. 

## Buttons

Table 1. XSLT Workbench Buttons Icon |  Name |  Description  
---|---|---  
![New icon](../images/u9_dianew.png) |  New |  Create new XML or XSLT definitions.  
![Open icon](../images/u9_diaopen.png) |  Open |  Open a file containing the desired XML or XSLT definitions.  
![Save icon](../images/u_store.png) |  Save |  Save the current XML or XSLT definitions  
![Validate XSLT](../images/u8_cmpsyntax.gif) |  Validate |  Validates the XML using the DTD specified in the Validation File.   
![Test XSLT icon](../images/u8_cmptest.gif) |  Test XSLT |  Activates the [USYSXSLT](USYSXSLT.md "USYSXSLT is a Uniface component that provides services for transforming XML streams at runtime using XSLT stylesheets.") component, which transforms the Source XML using the  XSLT File, and displays the results in the Result XML pane. The USYSXSLT component is supplied with the XML stream loaded into the Workbench, and the path to the XSLT file.   
  
## Fields

  * Validation FileDTD to use for validation

  * Source XMLdisplays the test data for testing the XSLT file. 

Create, load, edit and save XML files (with, by default, an .xml file name extension). When an XSLT file is tested, the displayed XML file is used as an input stream. 

  * XSLT Filedisplays the XSLT file. 

Create, load, edit, save, and test XSLT files (with, by default, an .xsl file name extension). 

  * Result XMLdisplays the XML resulting from running the transformation 

View, validate, and save the XSLT output. Normally the result is another XML file, but could be another text-based format. 

## How to

[Developing XSLT Stylesheets](Edit_XSLT_stylesheets.md "You can use the XSLT Workbench to define and test XSLT style sheets.")

**Related Information**  

XSLT

XSLT Workbench