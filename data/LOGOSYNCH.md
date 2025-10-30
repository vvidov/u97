[📋 Table of Contents](../toc.md)

---

# LogoSynch

Determines whether the logo screen and the Uniface application are launched in parallel or in sequence.

LogoSynch { = } off | on

## Arguments

offthe Uniface application is lauched at the same time as the logo window is started.

onthe startup logo is displayed first, followed by the Uniface application. 

## Defaults

Default value:  |  off   
---|---  
File Section:  |  [[application]](_APPLICATION__4E94CEB24CE6236CA164D149AAAFF1FE.html "The \[application\] section of the usys.ini file enables you set application-level defaults for the runtime application.")  
  
## Description

The time that the logo is displayed is determined by the LogoTime setting. Thus if LogoSynch is set on, the Uniface application will not start until this time has elapsed and the logo window has closed. 

![Note icon](../images/note_icon.gif)Note: Set LogoSynch on if Uniface appears to hang or crash when the startup logo (splash screen) is enabled. 

**Related Information**  

Logo

LogoTime