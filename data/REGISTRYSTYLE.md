[📋 Table of Contents](../toc.md)

---

# Registry_Style

Controls the position of logical printers in the Microsoft Windows registry. 

Registry_Style {=} BY_VERSION | BY_APSNAME

## Arguments

  * BY_VERSIONdefault, if this setting is not present. The resulting registry entry is:

HKEY_CURRENT_USER\Software\Uniface\Uniface Version

  * BY_APSNAMEkey the registry by application name. The resulting registry entry is:

HKEY_CURRENT_USER\Software\Uniface\Uniface Version\logprinter\ApsName

Default value:  |  BY_VERSION  
---|---  
File section:  |  [printer]   
  
When you use Registry_Style= BY_APSNAME, an extra copy of the registry key will be placed in the default position. This is a result of the default behavior that moves all registry settings to the default location. These extra logical printer keys do not influence run-time behavior.

**Related Information**  

[[printer]](_PRINTER__DD92593E5A90E7B26EF582309B4FCCFC.html "The \[printer\] section defines the fonts used for printing, and logical printer definitions.")