[📋 Table of Contents](../toc.md)

---

# Defining Print Job Models

You need to define a print job model before you can print. 

  1. Issue a ^PRINT structure editor command. For example, in Windows, choose File ► Print. 

This displays the Uniface Print dialog. 

  2. Clear the Print Job Model field, then click >> to display a list of available models.

  3. Click New to open the Define Print Job Model dialog, or select a model and click Edit to change an existing model.

  4. Specify the name and other details of the print job model.

     * Nameprint job model name

     * Device Typedevice translation table to use for this print job model

     * Print Queuedestination of the printed output

     * Print Optionsadditional operating system options

     * Device Modepredefined page formatting for a specific Device Type

     * Marginsmargins of the printed output, expressed in terms of lines and characters

     * Print using colors

     * Print black on white

At the very least, you need to specify a Name and the device translation table in Device Type.

  5. Clear the Device Type field or enter a profile (for example `P_*`) and click >> to display the list of available device translation tables. Select a table and click OK.

  6. Click OK to save the print job model.

## Example: Typical Print Job Model for Windows

The following print job model uses the enhanced printing device translation table for Windows (Device Type: P_MSWINX) and invokes the Windows Print dialog box so that the user can configure and control printing (Print Queue: printman).

![Define Print Job Model dialog](../images/printJobModel_Win.png)

**Related Information**  

Print Job Models

Define a Logical Printer