[📋 Table of Contents](../toc.md)

---

# Migrate Logical Printers

As of Uniface 9.7, registry settings under the [HKEY_CURRENT_USER]\Software\Compuware are no longer used. If you have defined logical printers, the settings for these printers must be migrated to the new Registry key: [HKEY_CURRENT_USER]\Software\uniface.

A logical printer is a named collection of printer settings that are mapped to a physical printer. On Windows, these settings are stored in the Registry and referenced in the current initialization file under the LogPrinter setting. In Uniface 9.7, logical printer definitions must be migrated to new Registry keys.

![Note icon](../images/note_icon.gif)Note: Although the Regedit application has an option to export registry settings, we do not recommend using this to migrate Registry logical printers because the exported file contains absolute paths, so when it is imported, the settings are put in the same location. 

To migrate logical printer settings, you can use the $settings function to: 

  * Copy registry settings from a previous key to the new registry key.

  * Add the newly migrated logical printers to the current usys.ini file.

A code sample that does this is provided below.

![Caution icon](../images/caution_icon.jpg)Caution:

The code sample is intended as a guide. Making changes to the Registry can significantly affect your computer, so use due care when using this code. Although we have tested the code, Uniface is not responsible for changes you make to your Registry.

  1. Create a component, define a Proc module that will migrate the logical printers, and ensure that the module can be activated when the component is executed. 

  2. Copy the following code and paste into your Proc module.

![Note icon](../images/note_icon.gif)Note: When copying and pasting GOLD characters, they could be corrupted. To make it easier to fix, they are defined as constants that can be edited in one place. 
         
         ;- Registry source installation
         #define REGKEY = HKEY_CURRENT_USER\Software\Compuware\Uniface\USYS9
         ;- Gold characters
         #define GOLD_STAR = "*"
         #define GOLD_SEMICOLON = ";"
         
         variables
           string vCurrSection, vSections, vCurSectionKey
           string vCurDataItemName, vCurDataItemType, vDataItems
           string vPrinterNames, vPrinter
           string vIniPrinters
         endvariables
         
         ;- #############################################
         ;- Registry settings
         ;- #############################################
         vSections = $setting ("", $concat("<REGKEY>\", <GOLD_STAR>) , "REGKEYS")
         
         ;- Do not process State and History
         delitem/id vSections, "State"
         delitem/id vSections, "History"
         
         forlist vCurrSection in vSections
           vCurSectionKey = $concat("<REGKEY>\",vCurrSection)
           vDataItems = $setting ("", $concat(vCurSectionKey, "\", <GOLD_STAR>) , "REGVALUES")
         
           ;- Make sure that you copy a printer
           ;- Printers start with PRT_ and contain DEVMODE and DEVNAMES
           if ($item("DEVMODE", vDataItems) != "" & $item("DEVNAMES", vDataItems) != "" & vCurrSection[1,4] == "PRT_") 
            forlist/id vCurDataItemName, vCurDataItemType in vDataItems
               putitem vPrinterNames, -1, vCurrSection
         
               ;- Only add setting to the Registry if it doesn't exist yet
               if ($item(vCurDataItemName, $setting ("", $concat(vCurrSection, "\", vCurDataItemName) , "REGVALUES")) == "")
         
                 ;- Because HKEY_CURRENT_USER\Software... is not used in the target, 
                 ;- the location of the current Uniface installation will be used by default
                 $setting("", $concat(vCurrSection, "\", vCurDataItemName), "REGDATA") = $setting ("", $concat(vCurSectionKey, "\", vCurDataItemName) , "REGDATA")
               endif
             endfor
           endif
         endfor
         
         ;- #############################################
         ;- INI file settings
         ;- #############################################
         
         ;- If any logical printers were found, Add them to the INI file
         if (vPrinterNames != "") 
         
           ;- Get a list of current printers in currently used ini file
           vIniPrinters = $setting("", "printer\logprinter", "INIDATA") 
           vIniPrinters = $replace(vIniPrinters, 1, ",", <GOLD_SEMICOLON>, -1)
           forlist vPrinter in vPrinterNames
             ;- Add newly added printers to current list
             putitem vIniPrinters, -1, vPrinter 
           endfor
           ;- Ensure that the list of printers are unique
           sort/list vIniPrinters, "U" 
           vIniPrinters = $replace(vIniPrinters, 1, <GOLD_SEMICOLON>, ",", -1)
         
           ;- Save newly created list of printers to INI file
           $setting("", "printer\logprinter", "INIDATA") = vIniPrinters 
         endif

  3. Run the component and execute the code.

The logical printer definitions are moved.

Uniface Logical Printer Definitions in the Registry Before Migration   
---  
![Old registry definitions for logical printers](../images/logicalPrinterRegistryOld.png)  
  
Uniface Logical Printer Definitions in the Registry After Migration   
---  
![New Uniface Registry key after migrating logical printers](../images/logicalPrinterRegistryNewAfter.png)  

**Related Information**  

[LogPrinter](LogPrinter.md "Specifies one or more logical printers for the application. Windows only.")

Define a Logical Printer