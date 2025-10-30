[📋 Table of Contents](../toc.md)

---

#  Printing from Uniface

Uniface supports printing from presentation components, which determine the content and layout of the data to be printed. 

The appearance of the printed output depends on other factors, such as the operating system, the printer, and Uniface font mappings. Uniface uses device translation tables to handle output to printers, and print job models to define named collections of printer attributes. Printing itself is handled by the operating system and the output device. 

You define logical printers to specify a group of printer settings for a physical printer. For example, you can define one logical printer for double-sided printing and another one for single-sided printing. One or more logical printers can be mapped to the same physical printer. 

Enhanced printing provides support for printing text in proportional fonts and printing in a layout that better matches what is displayed on the screen (widget-dependent printing). This includes support for printing to PostScript. Uniface does not support printing to PDF directly, but it is possible to direct PostScript files to a PDF printer or third-party PDF utility.

## Printing Process

The basic print process is as follows:

  1. A print command is issued, either by the ^Print structure editor function or by a Proc print or print/ask statement.

  2. Unless the print statement has been used alone, a dialog is displayed. This enables the user to choose the print mode (what gets printed) and print job model (printer and layout attributes).

  3. Uniface builds a temporary file using the specified print job model. 

  4. Unless otherwise specified by the print job model, Uniface issues the applicable operating system command to submit the file for printing. 

  5. The operating system submits the file to the printer.

  6. The printer interprets and transcribes the file.

**Subtopics**

  * [Enhanced Printing](EnhancedPrinting.md)  
Enhanced printing uses features of the native GUI to print from Uniface applications on Windows. This makes it possible to print using proportional fonts, images, and layouts that better match what is displayed on the screen (widget-dependent printing).
  * [PostScript Support](PostScriptSupport.md)  
Uniface supports output to PostScript files. PostScript files can be directed to a third-party utility for printing or conversion to PDF. This is useful for batch PDF generation, but also provides enhanced printing capabilities on non-Windows platforms.
  * Define a Logical Printer  
On Windows, you can define a logical printer, which is a named collection of printer settings for a physical printer. You can define more than one logical printer for the same physical printer. 
  * [Designing Components for Printing](componentsForPrinting.md)  
Any presentation component can be used for printing, but report components are the most appropriate choice when you need to provide specialized print control or batch processing. A report component does not allow user interaction or database I/O. 
  * [How Uniface Prints](HowUnifacePrints.md)  
When printing a form or report, Uniface begins with the first occurrence it encounters in the component, reading vertically from top to bottom. When necessary, field and entity frames are expanded, so that data that does not fit in the frame is also sent to the print file. 
  * [Creating a Custom Print Dialog](Create_a_custom_print_dialog_box.md)  
You can create your own print dialog box that includes an operation to handle printing. 

**Related Information**  

[Device Translation Tables for Printing](Enhanced_printing_device_translation_tables_IS.md "Printer device tables are a collection of sequences \(control codes\) associated with specific logical functions \(such as bold, form feed, and init\). The sequences begin with the escape character and are referred to as escape sequences.")

Printing Character Sets

Printing Unicode