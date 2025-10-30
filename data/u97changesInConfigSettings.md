[📋 Table of Contents](../toc.md)

---

# Uniface 9.7: Changes in Configuration Settings

A number of changes have been made to initialization settings and logicals. 

Table 1. New and Changed Assignment Settings and Logicals Initialization Setting |  Description |  Version  
---|---|---  
[[WEB]](_WEB_225B808AD92F49F29C5037DBB9B2F050.html "The \[WEB\] section contains assignment settings that are applicable to the Uniface Web Application Server \(WASV\).") |  A new file section has been added to the Web Application Server assignment file.  If the settings it contains, or their aliases in the [SETTINGS] section, are set multiple times, Uniface will use the last setting it encounters. |  New in 9.7.01  
[$CODE_BASE](CODE_BASE.md "Specify the location of the web syntax applet files.") |  Specifies the location of the web syntax applet files for static server pages. Replaces $WEB_CODE_BASE, which is deprecated.  |  New in 9.7.01  
[$HTML_GENERATION](HTML_GENERATION.md "Set the number of comment lines Uniface inserts in a web page generated from a server page.") |  This setting should now be defined in the [WEB] section. The [SETTINGS] location is deprecated (although still accepted). |  Changed in 9.7.01  
[$JS_BASE_URL](JS_BASE_URL.md "Specify the URL where JavaScript files for dynamic server pages are located at runtime.") |  This setting should now be defined in the [WEB] section. The [SETTINGS] location is deprecated (although still accepted). |  Changed in 9.7.01  
[$SERVER_SECRET](SERVER_SECRET.md "Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser.") |  Specifies a unique string to be used as a key in calculating the hash-values used to protect non-editable fields from being modified in a web browser. Replaces $WEBKEY. |  New in 9.7.01  
UHTTP_DEF_AUTH |  Uniface logical that determines the default authentication scheme to be used by the web server when processing UHTTP SEND requests. |  New in 9.7.01 G102  
[$UHTTP_DEF_PROXY_AUTH](UHTTP_DEF_PROXY_AUTH.md "Assignment setting that determines the default authentication schema to be used by the proxy server \(if used\) when processing UHTTP SEND requests.") |  Specifies the default authentication scheme to be used by the proxy server (if used) when processing UHTTP SEND requests. |  New in 9.7.01 G102  
[$UNIFACE_RUNTIME_BASE_URL](UNIFACE_RUNTIME_BASE_URL.md "Specify the URL where the runtime JavaScript and CSS files for Uniface are located.") |  Specify the URL for JavaScript and CSS files that are used by DSP components.  |  New in 9.7.01  
[$WEBGEN_X_FOR_DEFAULT](WEBGEN_X_FOR_DEFAULT.md "Determines the default value of the x-for placeholder attribute for attached labels in static server pages.") |  This setting should now be defined in the [WEB] section. The [SETTINGS] location is deprecated (although still accepted). |  Changed in 9.7.01  
[$WEBGEN_X_ID_DEFAULT](WEBGEN_X_ID_DEFAULT.md "Determines the default value of the x-id placeholder attribute for fields in static server pages.") |  This setting should now be defined in the [WEB] section. The [SETTINGS] location is deprecated (although still accepted). |  Changed in 9.7.01  
[$WEBGEN_X_ID_INSNAME](WEBGEN_X_ID_INSNAME.md "Determines whether webgen appends the instance name of the static server page to the id attribute that it generates for the x-id placeholder attribute.") |  This setting should now be defined in the [WEB] section. The [SETTINGS] location is deprecated (although still accepted). |  Changed in 9.7.01  
$WEB_CODE_BASE |  Deprecated (although still accepted). Use [WEB]/$CODE_BASE instead. |  Deprecated in 9.7.01  
$WEBKEY |  Deprecated (although still accepted). Use [WEB]/$SERVER_SECRET instead. |  Deprecated in 9.7.01  
  
Table 2. New and Changed Initialization Settings Initialization Section/Setting |  Description |  Version  
---|---|---  
[[areaframes]](_areaframes__3845233F7819428F9D5AEBB7A137A884.html "The \[areaframes\] section is used to set properties for area frames in Form and Report components.") |  New file section contains area frame property definitions. It enables you to style the appearance of area frames based on their name. |  New in 9.7.01  
[[entities]](_entities__009CB4B5DE7A47129E50771977D9403A.html "The \[entities\] section is used to set widget properties for the default entity widget used to represent entities in form components on Windows. It is possible to set the widget properties for the widget, for specific entities, for all entities with the same name, or for an entity in a specific form component.") |  New file section specifies default widget properties for entities displayed with the default entity widget on Windows.  It is possible to set the widget properties for all entities, for all entities with the same name, or for an entity in a specific form component.  |  New in 9.7.01  
[[screen]](_screen__1056F3C131F04520A60312AFD7F6BA14.html "The \[screen\] section of the initialization file defines the fonts used in the GUI user interface and additional settings for screen display.") |  The following font definitions have been added to the default usys.ini file:

  * IDFButtonText
  * IDFButtonTextLarge
  * IDFCategories

![Note icon](../images/note_icon.gif)Note: If these definitions are missing, buttons in the Development Environment and Debugger may have an incorrect appearance. |  New in 9.7.01  
[[widgets]](_WIDGETS__9B1C4E2D9C6013F6FB77F66CEE71CA5E.html "The \[widgets\] section defines the logical widgets supported by Form and Report components. It is used to map logical to physical widgets, to set default widget properties, and to define custom logical widgets..") |  The following new Uniface widgets have been defined in the default usys.ini file: 

  * IDFSpeedSearch
  * IDFTextCell
  * IDFButtonBottom
  * IDFButtonSide
  * IDFButtonHeader
  * IDFButtonImage
  * IDFButtonSpecial
  * IDFOpenProfile

![Note icon](../images/note_icon.gif)Note: If these definitions are missing, many buttons in the Development Environment and Debugger may not be available. |  New in 9.7.01  
[Accessibility](Accessiblity.md "Causes Uniface applications to return a technical name for supported field widgets. This can be used by testing tools to enable automated testing.") |  Causes Uniface applications to return a technical name for supported field widgets. This name can be used by testing tools acting as Microsoft Active Accessibility (MSAA) clients to implement automated testing. ![Note icon](../images/note_icon.gif)Note: Uniface currently supports this feature only for the Edit Box, Check Box, and Command Button. Although other widgets may return technical names, these are subject to change and Uniface does not support their use by testing tools. |  New in 9.7.01  
[AccessibleNameSeparator](AccessibleNameSeparator.md "Defines a string of characters that is used to identify parts of the MSAA accessible name for Uniface interface objects. By default, a dot is used as a name separator.") |  Defines a string of characters that is used to identify parts of the MSAA accessible name for Uniface interface objects. By default a dot is used, but this is not accepted by some tools. You can use this setting to provide an alternative separator. |  New in 9.7.01  
[DefEntity](DEFENTITY.md "Sets the widget properties of the default entity widget in Form and Report components. Windows only.") |  The DefEntity setting can also be specified in the new [entities] section of the .ini file, which supports additional properties. If set in both the [application] section and the [entities] section, the definition in the [entities] section is used. |  Changed in 9.7.01  
[SaveContainedForm](SAVECONTAINEDFORM.md "Determines whether the layout of contained forms is saved from one session to the next.") |  The initialization setting SaveContainedForm replaces SaveTabForm. ![Note icon](../images/note_icon.gif)Note: Uniface no longer reads the SaveTabForm setting. Thus, if you used this setting, you need to edit your initialization file and change it to SaveContainedForm. |  New in 9.7.01  
SaveTabForm |  Deprecated. It has been replaced by SaveContainedForm |  Deprecated in 9.7.01  
[PanelType](PANELTYPE.md "Enables or disables the session panel, and controls its position.") |  In the default Uniface installation, PanelType is set to No instead of Top. This means that it is no longer possible to show or hide the Uniface session panel using `[Gold X]`. To restore this functionality, edit usys.ini file. |  Change in 9.7.01  

**Related Information**  

[Uniface 9.6: Changes in Configuration Settings](u96changesInConfigSettings.md "A number of changes have been made to initialization settings and logicals.")

[Uniface 9.5: Changes in Assignment Settings](u95changesInAssignmentSettings.md "A number of changes have been made to assignment settings.")

[Uniface 9.5: Changes in Initialization Settings](u95changesInInitializationSettings.md "A new initialization setting has been added.")

[Uniface 9.4: Changes in Assignment Settings](u94changesInAssignments.md "A number of changes have been made to assignment settings.")

[Uniface 9.3: Changes in Assignment Settings](u93changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.2: Changes in Assignment Settings](u9201changesInAssignments.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Assignment Settings](U9101AssignmentSettingsChanges.md "A number of changes have been made to assignment files and sections.")

[Uniface 9.1: Changes in Initialization Settings](U9101InitializationSettingsChanges.md "A number of changes have been made to initialization settings.")