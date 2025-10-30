[📋 Table of Contents](../toc.md)

---

# Application Resources for Windows CE Deployment

When deploying on mobile devices, it is helpful to understand which Uniface and application files are required and what the preferred target location is on the mobile device.

The following tables show the required application files and their preferred locations. Note that:

  * Source locations reflect the default locations in the Uniface Development Environment. Your configuration may vary, especially for application components.

  * Target locations must be reflected in the application assignment file. 

  * Mandatory files must always be included in the distribution. Non-mandatory files are required only if the application requires them.

Table 1. Application Resources for Standardized Deployment File/Resource |  Description |  Default Source Location |  Preferred Target Location |  Mandatory?  
---|---|---|---|---  
AppName.uar |  Uniface archive file containing all the resources required on the mobile device. |  None |  None |  Yes  
Application.aps |  Application startup shell |  common\project\aps  |  AppName.uar |  Yes  
*.frm *.svc |  Application components |  common\project\frm common\project\svc |  AppName.uar |  Yes  
Global objects |  Global objects, including menus and panels, global Proc, constants, and variables, messages and texts, translation tables, formats, and counters.  |  Various  |  FileName.uar |  Yes  
Descriptors |  Descriptors, including component signatures, entity descriptors, entity layout descriptors, and DTDs. 1 |  Various  |  FileName.uar |  Yes  
Application.asn |  Application assignment file  |  None |  uniface\adm |  Yes  
*.dll |  Any 3GL components required by the application |  None |  common\bin |  No  
  
Table 2. Application Resources for Classic Deployment File/Resource |  Description |  Default Source Location |  Preferred Target Location |  Mandatory?  
---|---|---|---|---  
Application.aps |  Application startup shell |  common\project |  AppName.uar |  Yes  
*.frm *.svc |  Application components |  common\project |  AppName.uar |  Yes  
usys.urr |  Standard signatures |  uniface\usys |  uniface\usys |  Yes  
usysdesc.dsc |  Standard descriptors |  uniface\usys |  uniface\usys |  Yes  
udesc.urr |  Application signatures |  uniface\usys |  uniface\usys |  Yes   
uobj.dol |  Dynamic Object Library |  uniface\usys |  uniface\usys |  Yes  
Application.asn |  Application assignment file  |  None |  uniface\adm |  Yes  
*.dll |  3GL components required by the application |  None |  common\bin |  No  
  
Table 3. Uniface Files File/Resource |  Description |  Default Source Location |  Preferred Target Location |  Mandatory?  
---|---|---|---|---  
usysfrm.frm |  |  uniface\usys |  uniface\usys |  Yes  
usysprt.frm |  |  uniface\usys |  uniface\usys |  Yes  
usysdesc.dsc |  Standard descriptors |  uniface\usys |  uniface\usys |  Yes  
uniface.exe |  Uniface runtime executable |  common\bin |  common\bin |  Yes  
ucall.dll ulib.dll urtl.dll |  Uniface runtime DLLs |  common\bin |  common\bin |  Yes  
yrtl.dll |  Proc interpreter |  common\bin |  common\bin |  Yes  
mfc80u.DLL |  Microsoft MFC DLL |  common\bin |  common\bin |  Yes  
msvcr80.dll |  Microsoft C++ runtime DLL |  common\bin |  common\bin |  Yes  
ugui.dll umsw.dll |  GUI drivers |  common\bin |  common\bin |  Yes  
uico.dll |  Uniface icons |  common\bin |  common\bin |  Yes  
uimg.dll |  Image formats |  common\bin |  common\bin |  Yes  
ulat.dll |  Latin code page |  common\bin |  common\bin |  Yes  
uwid.dll |  Open Widget Interface |  common\bin |  common\bin |  Yes  
utree.dll |  Tree widget  |  common\bin |  common\bin |  No  
utcp10.dll |  TCP(1.0) connector  |  common\bin |  common\bin |  No  
uadc10.dll |  UDT driver layer  |  common\bin |  common\bin |  No  
umwpsv10.dll |  Uniface middleware  |  common\bin |  common\bin |  No  
uibm.dll  |  EBCDIC code pages  |  common\bin |  common\bin |  No  
udbe10.dll uedb10.dll uorl10.dll  useq10.dll |  Database connector DLLs DBE(1.0) connector  EDB(1.0) connector  ORL(1.0) connector  SEQ(1.0) connector  |  common\bin |  common\bin |  No  
usim.dll utra.dll uhan.dll  ukan.dll |  Language DLLs  |  common\bin |  common\bin |  No  

**Related Information**  

Standardized vs. Classic Deployment

Standardized Directory Structure

____________________

1|  For their default source locations, see Standardized Directory Structure.  
---|---