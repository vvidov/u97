[📋 Table of Contents](../toc.md)

---

# Device Mode

A device mode is a collection of predefined page formatting attributes for a device translation table. It controls the number of columns and lines, character width, line depth, and page orientation. Each printer device translation table has its own set of modes.

The printer device translation table is specified in Device Type. 

For example, if the Device Type is P_POSTSCRIPT, Device Mode 0 is normal A4 and mode 2 is U.S. Letter. 

The mode settings overrule the settings of the Microsoft Windows default printer. For example, if the page orientation of the Microsoft Windows default printer is set to landscape, and the page orientation of the Device Mode is portrait, the document is printed as portrait. 

![Caution icon](../images/caution_icon.jpg)Caution:

It is recommended not to specify Device Mode for a print job model that is intended for user control. Because Uniface uses the Device Mode to calculate page formatting and the user can select a different page size or orientation, it can lead to incorrect printing results 

## How to

In the Define/Edit Print Job Model form, you can click >> to display the details of the available device modes, and optionally select the mode. 

**Related Information**  

[Device Type](DEVICETYPE.md "Name of the device translation table to use for this print job model.")

[Device Translation Tables for Printing](Enhanced_printing_device_translation_tables_IS.md "Printer device tables are a collection of sequences \(control codes\) associated with specific logical functions \(such as bold, form feed, and init\). The sequences begin with the escape character and are referred to as escape sequences.")