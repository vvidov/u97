[📋 Table of Contents](../toc.md)

---

# usys.ini

The usys.ini file is the default initialization file for Uniface applications. 

Type| Value  
---|---  
Default location: | Depends on the value specified by the [/adm](adm.md "Specify the directory where the application's configuration files are located") switch.   
  
## Description

You can optionally create a local .ini file for your application that can be specified using the /ini command line switch. 

When Uniface looks for a setting, it does so in the following order: 

  * Local .ini file, as specified by the /ini switch on the command line 

  * usys.ini

The maximum length of a line in the .ini file, whether local or usys.ini, is 512 characters. 

## Windows CE

On Windows CE there is no .ini file support. Instead, all settings from usys.ini are stored in the Registry. Uniface can run correctly on a CE device with only the initial default settings, so only settings that cause Uniface to behave in a non-default manner need to be added to the registry. 

The registry keys are HKEY_CURRENT_USER\Software\Uniface\Uniface 9\FileSection.

## Unix

On Unix, the usys.ini file contains only the [install] and [webwidgets] sections.

## File Sections

The settings are grouped into sections that address specific aspects of the run-time environment. 

  * [[accelerators]](_ACCELERATORS__D29BAC8A08253F776F9BE5B5AB4812DB.html "The \[accelerators\] section enables you to map a logical function, such as fileopen to a keyboard sequence \(an accelerator\) such as Ctrl+F7.")

  * [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")

  * [[background] and [foreground]](_BACKGROUND__and__FOREGROUND__4C7B9C44AE4AAE5ACDFF3972FA952352.html "The \[background\] and \[foreground\] sections determine how Uniface video attributes are mapped to Uniface index colors. Each section defines four sets of eight colors, each specified as an RGB \(red, green, or blue\) value.")

  * [[colorbox]](_COLORBOX__3305465EB77B90BC5B77009572399885.html "Colors defined in the Custom Colors palette of the Windows Color dialog box.")

  * [[gfp]](_GFP__1C95A114E083A9BC6AB9AA2E11FB874E.html "The \[gfp\] section contains control settings used by the Component Editor.")

  * [[graphic filters]](_GRAPHIC_FILTERS__C119272F2FB3E8A43AC28FD073CDF8B3.html "The \[graphic filters\] section specifies the graphic filter DLLs that allow Uniface to support particular image file formats.")

  * [[help]](_HELP__4488E42E1729C7C7D6AA30C67E157DE1.html "The \[help\] section specifies the files to be used when online help is requested \(by the help Proc statement\) within the Development Environment, within displayed messages, or from a Uniface application.")

  * [[history]](_HISTORY__CC954F71B4B76028F50D5446A4E80DC3.html "The \[history\] section records the most recent command lines used to start Uniface. A maximum of 10 command lines can be recorded.")

  * [[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.")

  * [[install]](_INSTALL__0072839B4DC1D8EE0A652493CBDC12B8.html "The \[install\] section contains information about the current installation.")

  * [[layout]](_LAYOUT__EC2603CA94884F1E00F75CCCE64C66AC.html "This section is used to specify information that is used for form layouts.")

  * [[ocx]](_OCX__A81D69D7FD7BAB23029D98B503678317.html "The \[ocx\] section is used to specify information about the environment in which OCXs run.")

  * [[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")

  * [[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.")

  * [[single_instance]](_SINGLE_INSTANCE__EFBA8F4553350FD0E0762A201A01C050.html "This section is used to control whether applications can have more than one instance running.")

  * [[state]](_STATE__6747EAB3C0501094ACDB185829AD62D5.html "This section records the state of certain UPI objects when the user exits an application.")

  * [[toolbar]](_TOOLBAR__E3CDA5BCDE31E2D8271CF29F58232625.html "The \[toolbar\] section controls the content of the Uniface toolbar. This is available for all Uniface client/server applications. All settings in this section are automatically updated by Uniface whenever it terminates.")

  * [[uniface_dlls]](_UNIFACE_DLLS__CEC7A6063901D2C375C3909AEB993215.html "The \[uniface_dlls\] section specifies the DLLs used by Uniface.")

  * [[udde]](_UDDE__FAE40806F34CDA0AFA7E998DC8FDF417.html "The \[udde\] section controls the use of Dynamic Data Exchange \(DDE\) support from within a Uniface application.")

  * [[upi]](_UPI__6D9006D7A438027FE8EE85298AECA90B.html "The \[upi\] section determines the appearance or behavior of many Universal Presentation Interface \(UPI\) objects under Microsoft Windows.")

  * [[user]](_USER__5AFC3D761ACB9EB65D5E8C5C578AF2E8.html "The \[user\] section is optional. It contains the user name and optionally the password of the user who runs the current workstation.")

  * [[webwidgets]](_WEBWIDGETS__F845399B89A7EE3FCB86B835EFE182D6.html "The \[webwidgets\] section is used to map logical and physical web widgets for DSPs.")

  * [[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..")

**Related Information**  

[/ini](ini.md "Specify the initialization file or GUI resource file used by the application.")

[Configuration Settings: Initialization](INI_settings_IS.md "Initialization settings are used to configure the application on a specific platform.")