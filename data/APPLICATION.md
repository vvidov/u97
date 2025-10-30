[📋 Table of Contents](../toc.md)

---

# [application]

The [application] section of the usys.ini file enables you set application-level defaults for the runtime application. 

## Description

For example, you can specify a logo to appear when the application is started, or define the default colors and background images for the application shell, form windows, entities, and menus. 

The properties set by DefEntity, Shell, Window, and Menu are reflected in the Uniface Development Environment. They can be overridden by $entityproperties, $applproperties, and $windowproperties, respectively. 

## Settings

  * [DefEntity](DEFENTITY.md "Sets the widget properties of the default entity widget in Form and Report components. Windows only.")

  * [Icon](ICON.md "Specifies the icon to be used as the application icon when the application \(or session panel\) is minimized.")

  * [Logo](LOGO.md "Specifies the name of an image file to be used as the application startup logo \(splash screen\).")

  * [LogoTime](LOGOTIME.md "Specifies the time, in seconds, that the startup logo \(splash screen\) is displayed.")

  * [LogoSynch](LOGOSYNCH.md "Determines whether the logo screen and the Uniface application are launched in parallel or in sequence.")

  * [Menu](menu_ini.md "Set the font, color, and image properties for menus.")

  * [Shell](SHELL.md "Sets the default properties of the Windows application startup shell.")

  * [Tooltip](Tooltip.md "Control the size and length of time tooltips are displayed.")

  * [Window](WINDOW.md "Sets the representation properties that control the background color or image to be used in all windows of the application.")

**Related Information**  

[usys.ini](usys_ini.md "The usys.ini file is the default initialization file for Uniface applications.")

[$applproperties](applproperties.md "Set the representation properties of the startup shell.")

[$entityproperties](entityproperties.md "Return or set the current widget properties of an entity.")

[$windowproperties](windowproperties.md "Set or return the current window properties of a form instance.")