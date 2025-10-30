[📋 Table of Contents](../toc.md)

---

# Uniface 9.3: Changes in Command Line Switches

Changes have been made to the functionality of some command line switches and subswitches

Table 1. New Command Line Switches and SubswitchesSwitch | Description  
---|---  
/cpt[/cpt](cpt.md "Compile all components, including forms, reports, server pages, services, entity services, and session services.") | Compile all components  
/plg[/plg](plg.md "Puts messages in the specified log file.") | Puts messages in the specified log file. This switch takes precedence over any log file specified with the $PUTMESS_LOG_FILE assignment setting.   
/sym[/sym](sym.md "Specify whether object references are generated during compilation, and where they are located.") | Specify whether to generate symbol tables, and where they should be located.  
  
Table 2. Changed Command Line Switches and SubswitchesSwitch | Description  
---|---  
/dis[/dis](dis.md "Create a set of application distribution files containing compiled application objects.") /ins[/ins](ins.md "Install \(or reinstall\) the requested Uniface information from the installation kit.") /dol[/dol](dol.md "Create or re-create the USYS:uobj.dol file for classic deployment.") /urr/urr | The files that are produced by these switches are now in zip format, although their names are unchanged.   
/who/who | The default output has been changed to provide more information, including the release update, directory paths, and $RES and $RSO logical paths. The installed drivers and logical paths are no longer listed by default, but can be shown by setting /who=2. The C runtime library, byte sequence, and default video attributes are no longer shown.   

**Related Information**  

[Resource Manager](ResourceManager.md "The Uniface Resource Manager \(URM\) is a command-line utility for manipulating Uniface application resources. It features zip file manipulation functions, conversion operations for updating UAR, DOL, URR, and DIS files, and support for the standardized archive directory structure and file redirection mechanisms.")

urm

[Uniface 9.2: Changes in Command Line Switches](u9201changesInCommandLineSwitches.md "Changes have been made to the functionality of some command line switches and subswitches")

[Uniface 9.1: Changes in Command Line Switches](U9101CommandLineSwitchChanges.md "Changes have been made to the functionality of some command line switches and subswitches")