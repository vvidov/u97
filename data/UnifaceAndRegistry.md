[📋 Table of Contents](../toc.md)

---

# Uniface and the Registry

On Windows, Uniface saves logical printers, application layout state, command line history, and other settings in the Windows Registry.

## Default Registry Locations

When a Uniface application is started, it first looks in an application-specific registry key for information, if there is one. If it cant find it there, it looks in the default registry key. 

  * Default registry keys are stored under HKEY_CURRENT_USER\Software\Uniface\Uniface Version\. Uniface stores logical printer definitions, command line history, and form layout state here.

  * Application-specific registry keys are stored under HKEY_CURRENT_USER\Software\Uniface\Uniface Version\AppName. This is the default location on Windows CE. 

  * Initialization settings for Windows CE are stored in the Registry rather than an .ini file. The default settings, which apply to all Uniface applications, are stored in the registry keys HKEY_CURRENT_USER\Software\Uniface\Uniface Version. 

  * Installation information for Uniface 9 and Uniface Router are stored under HKEY_LOCAL_MACHINE\SOFTWARE\Uniface\Uniface Version\Application.

  * COM options (set with the Uniface COM Configuration utility) are stored under HKEY_LOCAL_MACHINE\SOFTWARE\Uniface\Uniface Version\MyComDefinition. 

![Note icon](../images/note_icon.gif)Note: When a Uniface 32-bit application is installed on a 64-bit machine, HKEY_LOCAL_MACHINE definitions are stored under HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432\Uniface\Uniface Version\Application. 

Prior to Uniface 9.6.06, information was stored under Compuware registry keys. These keys may still be present in the Registry, but they are no longer used in Uniface 9.7 and higher versions 

## Editing the Registry 

You can have Uniface delete layout state information using the Setup Utility. Click the Uniface icon in the application title bar and choose Setup. In the State tab, select Delete current layout geometry from settings on app exit. For more information, see [Deleting Stored Layouts](HISTORY_A204B3BC3DA46ECF118ECE721B8C8FAF.html#reference_A204B3BC3DA46ECF118ECE721B8C8FAF__section_4C2CEFA6A117BF92D1591BB36646F0B3).

You can use the $setting and deletesetting Proc instructions to read, write, and delete entries in the Registry.

![Caution icon](../images/caution_icon.jpg)Caution:

Making changes to the Registry can significantly affect your computer, so use due care when using $setting and deletesetting. Uniface cannot be held responsible for changes you make to your Registry. 

**Related Information**  

[$setting](setting.md "Retrieve, add, or change configuration settings. Depending on the platform, settings may be stored initialization files, assignment files, environment variables, logicals, data areas, or the Windows Registry.")

[deletesetting](deletesetting.md "Delete initialization settings.")

[Setup Utility](SetupUtility.md "The Setup utility enables you configure a Uniface application to your local environment and preferences. It makes it possible to change selected initialization settings in usys.ini without restarting the application.")

[Configuring the COM Connector](configure_the_COM_driver.md "The COM connector provides full COM connectivity for Uniface applications.")

[Migrate Logical Printers](migrateLogicalPrinters.md "As of Uniface 9.7, registry settings under the \[HKEY_CURRENT_USER\]\\Software\\Compuware are no longer used. If you have defined logical printers, the settings for these printers must be migrated to the new Registry key: \[HKEY_CURRENT_USER\]\\Software\\uniface.")

[Installing the Uniface Router as a Service](InstallingURouterAsService.md "On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.")