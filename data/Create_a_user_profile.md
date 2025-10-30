[📋 Table of Contents](../toc.md)

---

# Create an Installation User Profile

You must have a user profile that has restore authority on the iSeries system. The iSeries restore commands RSTLIB and RSTOBJ are usually shipped with a public authority level of *EXCLUDE. 

Use the following guidelines for setting user profiles and authorities:

  * We suggest that you use a user profile with an authority level equivalent to that for QSECOFR for installing Uniface. Consult your iSeries system administrator if the QSECOFR user profile is unavailable.

  * Identify a user profile to be used to own the Uniface product objects. The suggested name for this user profile is UNIFSID; in this documentation, UNIFSID is assumed to be the user profile in use. System-provided user profiles (such as QSECOFR and QSYSOPR) are _not_ allowed by the operating system. The user using the installer must have *ALLOBJ authority. If you do not want to give *ALLOBJ authority to UNIFSID, you can change the owner of UROUTER (Uniface Router) to a user profile of your choice that has that level of authority.

  * The user using AS400INS or running LODRUN must have *USE authority for the following CL commands: CRTJOBD, CRTJOBQ, CRTSBSD, CRTCLS, CRTPRTF, RSTLIB, RSTOBJ, CPY, and CPYFRMSTMF. Alternatively, the user must have *ALLOBJ authority and, if AS400INS is used to create a subsystem, *JOBCTL authority. 

  * In addition, to install DLM, this user profile must be authorized to create a directory in the IFS, but it does not have to be the root directory (/).

  1. Create a user profile for the owner of the Uniface product objects:
         
         CRTUSRPRF UNIFSID PASSWORD(Password)
            USRCLS(*PGMR) SPCAUT(*ALLOBJ *JOBCTL)
            TEXT('Uniface Product User Profile')

where Password is the password associated with the UNIFSID user profile.

![Note icon](../images/note_icon.gif)Note: UNIFSID was the owner of the Uniface objects when the objects were saved. To properly reestablish Uniface object ownership, the UNIFSID ID should exist before the Uniface product is installed.

  2. If you are using a different code page from the default Uniface code page, you must add the additional parameter CCSID(CodePage)

where CodePage is one of the supported Uniface code pages: 

Table 1. Supported code pages for iSeries Code page |  CCSID  
---|---  
US English |  37  
German |  273  
Finnish; Swedish |  278  
Italian |  280  
Spanish |  284  
French |  297  
Hebrew |  424  
International Latin-1 |  500  
Multilingual Latin-2 |  870  
Japan Katakana |  930   
Korean |  933  
Simplified Chinese |  935  
Japan English |  939  
German |  1141  
Finnish; Swedish |  1143  
Italian |  1144  
Spanish |  1145  
French |  1147  
International Latin-1 |  1148