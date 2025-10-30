[📋 Table of Contents](../toc.md)

---

# Standardized Directory Structure

Runtime objects are always stored in a fixed directory structure, both when generated during compilation and when packaged in a UAR file for deployment. 

The following table shows the directories and naming conventions used for application resources. 

Table 1. Directory Structure and Naming Conventions for Resources Object Type |  Standardized Locations  
---|---  
**Application Shells and Components** 1 |    
Application shell  |  \aps\Application.aps   
Dynamic Server Page |  \dsp\Component.dsp   
Form  |  \frm\Component.frm   
Service  |  \svc\Component.svc   
Report  |  \rpt\Component.rpt   
Entity Service  |  \esv\Component.esv   
Session Service  |  \ssv\Component.ssv   
Server Page  |  \usp\Component.usp   
Server Page htms file  |  \hts\Component.hts   
**Global Objects** 2 |    
Menu  |  \men\Menu@Library@Language.men   
Panel  |  \pnl\Panel@Library.pnl   
Global Proc  |  \prc\Proc@Library.prc   
Global Variables |  \prc\$$REGISTER@Library.prc   
Messages and Help Texts |  \msg\Message@Library@Language.msg   
Glyph |  \gly\Glyph@Library@Language@Class.gly   
Keyboard/DBMS Translation Tables |  \ktt\TranslationTableLibrary@.ktt   
Device/Printer Translation Tables  |  \dvc\DeviceTable@Library.dvc   
Drag and Drop formats  |  \fmt\Format@Library@Language.fmt   
**Signatures and Descriptors** 3 |    
Component Signature  |  \sig\Component.sig   
Entity Layout Descriptor |  \edx\Entity@Model.edx  
Entity Descriptor 4 |  \edc\Entity@Model.edc  
DTDs 3 5 |  \dtd\Entity@Model.dtd   
Entity Data Export 6 |  \uni\Model@Entity{.xml}   
Text Files |  \txt\FileName{.ext}   
Unicode (UTF-8)  |  \uni\FileName{.ext}   
Unknown Files  |  \fil\FileName{.ext}   
Binary Files  |  \fil\FileName{.ext}   
Numgen Counters 7 |  \cnt\Counter@Library.cnt   
Other resource files, such as map file (usysmap.dsc), ReadMe, and Help Files 8 |  Text files: \txt\FileName{.ext}  Binary files: \fil\FileName{.ext}   

**Related Information**  

[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.")

____________________

1|  In classic deployment, components and startup shells can be in any directory specified in the [FILES] section of the assignment file, although the file names themselves always use the same conventions.  
---|---  
2|  In classic deployment, global objects are located in uobj.dol.  
---|---  
3|  In classic deployment, these resources are located in usys.urr.  
---|---  
4|  In classic deployment, these resources are located in usys.urr and usysdesc.dsc.  
---|---  
5|  DTD files created by Uniface are compiled objects. They are not normal DTDs, which are text files.  
---|---  
6|  In classic deployment, the files can be in any user-specified file listed in the [FILES] section of the assignment file.  
---|---  
7|  Numgen counters do not appear as resources, but can act as initial values for applications. They can be exported, similar to entities.   
---|---  
8|  In classic deployment, the files can be in any user-specified file listed in the [FILES] section of the assignment file.  
---|---