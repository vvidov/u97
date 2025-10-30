[📋 Table of Contents](../toc.md)

---

# Developing XSLT Stylesheets

You can use the XSLT Workbench to define and test XSLT style sheets.

Table 1. XSLT Workbench Buttons Icon |  Name |  Description  
---|---|---  
![New icon](../images/u9_dianew.png) |  New |  Create new XML or XSLT definitions.  
![Open icon](../images/u9_diaopen.png) |  Open |  Open a file containing the desired XML or XSLT definitions.  
![Save icon](../images/u_store.png) |  Save |  Save the current XML or XSLT definitions  
![Validate XSLT](../images/u8_cmpsyntax.gif) |  Validate |  Validates the XML using the DTD specified in the Validation File.   
![Test XSLT icon](../images/u8_cmptest.gif) |  Test XSLT |  Activates the USYSXSLT component, which transforms the Source XML using the  XSLT File, and displays the results in the Result XML pane. The USYSXSLT component is supplied with the XML stream loaded into the Workbench, and the path to the XSLT file.   
  
To develop and test XSLT stylesheets:

  1. Choose Utilties ► Edit XSLT to start the XSLT Workbench.

  2. To create a new XSLT file, enter the XSLT instructions in the XSLT File pane.

Alternatively click Open XSLT to open an XSLT file.

By default, an .xsl file name extension is used. 

  3. To test the XSLT file, click Load XML to load an existing test XML file (with, by default, an .xml file name extension).

Alternatively, enter XML directly in the Source XML pane. 

  4. To validate the source XML stream, select a DTD file in the Validation File field, and click Validate.

  5. Click Test XSLT icon to test the XSLT file using the Source XML file as the input XML stream.

The output XML stream is displayed in the Result XML pane. 

  6. To save the result stream to a file, click Save Results. 

  7. To validate the result XML stream, select a DTD file in the Validation File field and click Validate.

**Related Information**  

XSLT Workbench