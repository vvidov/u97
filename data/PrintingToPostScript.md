[📋 Table of Contents](../toc.md)

---

# Printing to PostScript

To print to PostScript, you need to define a print job model that uses the P_X11 translation table.

To print output to PostScript:

  1. Define a Print Job Model, setting the properties as follows: 

Property |  Value |  Description  
---|---|---  
Name: |  Name |  Enter a meaningful name, such as `PS`  
Device Type:  |  `P_X11` |  For more information, see [Device Translation Tables for Printing](Enhanced_printing_device_translation_tables_IS.md "Printer device tables are a collection of sequences \(control codes\) associated with specific logical functions \(such as bold, form feed, and init\). The sequences begin with the escape character and are referred to as escape sequences.")..  
Print Queue:  |  Blank, BatchFile or other process |  Leave this field blank to save the output as a PostScript file with the standard Uniface print file name FormName.Pnn.  Alternatively, specify a batch file or other print queue that will be used to handle the output. For example, if you are using a utility to generate PDF files, you can specify the batch file containing the commands to address and configure the utility.  
Top Margin: |  Lines |  Values for margins to position the output properly. A Top Margin of at least 4 (lines) is recommended. (optional)  
  
For more information, see [Defining Print Job Models](DEFINING_A_PRINT_JOB_MODEL.md "You need to define a print job model before you can print.").

  2. If you require fonts that are not included in the standard set delivered with Uniface, copy the Adobe Font Metric files (*.afm) to the \common\afm directory.

For more information, see [Font Support for PostScript Output](FontSupport_for_Postscript.md "Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.").

  3. If you want to change the fonts and sizes used for printing, add a [postscript] section to usys.ini (on WIndows), or edit the [FONTS] section of the psdef.txt file (on Unix). 

For more information, see psdef.txt and [[postscript]](_POSTSCRIPT_C95B4ABB5AA55977655E749451055DE9.html "The \[postscript\] section defines logical fonts that override those used by default when printing to PostScript on Windows.").

**Related Information**  

[Font Support for PostScript Output](FontSupport_for_Postscript.md "Font rendering for PostScript depends on the font files on your machine. Only Adobe PostScript Type 1 fonts are supported for PostScript printing.")

[Defining Print Job Models](DEFINING_A_PRINT_JOB_MODEL.md "You need to define a print job model before you can print.")