[📋 Table of Contents](../toc.md)

---

# Define a Logical Printer

On Windows, you can define a logical printer, which is a named collection of printer settings for a physical printer. You can define more than one logical printer for the same physical printer. 

## Before You Begin

Output can be sent to the printer only if the device table specified in the print job model is appropriate to the platform and printer. For more information, see [Defining Print Job Models](DEFINING_A_PRINT_JOB_MODEL.md "You need to define a print job model before you can print.").

  1. Click the icon in the Uniface application title bar and choose Setup to start the Uniface Setup dialog.

  2. Click the Printer tab and click Add.

The Printer definition dialog is displayed, with the default physical printer for your machine automatically selected.

  3. Enter the name of the new logical printer, for example def_landscape. 

  4. Click >> to display the Windows Print Setup dialog, and set the printer properties that you want this logical printer to have, such as orientation, paper size, paper source, double-sided, and so o, and press OK.

  5. Press OK in the Printer definition dialog.

The new logical printer is now visible in the Printer tab.

![Graphical content.](../images/setupPrinter.png)

  6. Click OK in the Printer tab to save the definition in the Registry and add the logical printer to the LogPrinter setting in usys.ini.

**Related Information**  

[LogPrinter](LogPrinter.md "Specifies one or more logical printers for the application. Windows only.")

[Print Job Models](PRINT_JOB_MODEL.md "A print job model is a named collection of printer attributes that determine how and where Uniface forms or reports are printed, including details of the device type, margins, and so on. A print job model must be available before you can print.")

[Migrate Logical Printers](migrateLogicalPrinters.md "As of Uniface 9.7, registry settings under the \[HKEY_CURRENT_USER\]\\Software\\Compuware are no longer used. If you have defined logical printers, the settings for these printers must be migrated to the new Registry key: \[HKEY_CURRENT_USER\]\\Software\\uniface.")