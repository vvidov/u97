[📋 Table of Contents](../toc.md)

---

# File Assignments and Redirection

Non-DBMS files can include Uniface application resource files (such as UAR, DOL, URR, and XML files) that Uniface controls, as well as non-Uniface files (such as HTML files and text files) that may be used by the application. Uniface finds these files using locations listed in the [RESOURCES] assignment file section, and/or by file assignments in the [FILES] section. File assignments in the [FILES] section can be used to redirect non-DBMS files to other locations.

## Standardized Deployment

For standardized application deployment, Uniface expects its application files (such as components, startup shell, and all other objects) to be located in a fixed directory structure, usually in one or more UAR files. For example, all form components (*.frm) are located in a \frm directory, either in a UAR file or in some other location. The UAR or directory is specified in the [RESOURCES] section. 

Non-Uniface files and their locations are listed in the [FILES] section. This section contains file assignments that specify a logical file name on the ladt and the actual file name and location on the right. It is possible to redirect files from one location to another using file assignments. 

For example, in the following assignment, the logical file contacts.xml is assigned to the location c:\myApp\zip\contacts.xml

     [FILES] 
    contacts.xml = c:\myApp\contacts\contacts.xml

It is possible to redirect non-Uniface files listed in the [FILES] section to locations specified in the [RESOURCES] section using the $RES path. For example, the following assignment instructs Uniface to locate contacts.xml in a zip file whose location is specified by the [RESOURCES] section.

     [FILES]
    contacts.xml $RES:mydata.zip
    
    [RESOURCES]
    c:\MyApp\myapp.uar
    c:\MyApp\mydata.zip

![Note icon](../images/note_icon.gif)Note: During development, it is possible to redirect non-Uniface files listed in the [FILES] section to locations specified by the $RESOURCES_OUTPUT setting. This setting specifies the location of compiled application sources or application resources required for testing and debugging. 

## Classic Deployment

For classic deployment, _all_ non-DBMS files are listed in the [FILES] section and assigned to their actual locations. For example:

     [FILES]
    USYS:uobj.dol = C:\MyApp\uobj.dol
    USYS:udesc.urr = C:\MyApp\udesc.urr
    *.frm = C:\MyApp\*.frm
    *.svc = C:\MyApp\*.svc
    *.aps = C:\MyApp\*.aps
    *.log = C:\MyApp\log*\.log

You need to set the following path to access your DOL files:

     [FILES]
    USYS:*.dol PathName\*.dol

It is important that you specify USYS: in the PathName because Uniface references usys.dol and uobj.dol from the USYS directory.

## Redirection

Be specific when file names include a path. For example: The input file d:\myXML\TheFile.xml substitutes to C:\workXMLd:\myXML\TheFile.xml if the assignment setting is only *.xml = c:\workXML\\*.xml. To avoid this, use settings similar to the following:

     [FILES]
    *:*\*.xml = *:*\*.xml
    *\*.xml = *\*.xml 
    *.xml = C:\workXML\*.xml

You can also make use of USYS path logicals to specify file locations. For more information, see USYS Path Logicals.

Assignment file redirections accept ZIP archive definitions, where for example a file defined in the left part is redirected to a ZIP in the right definition of the assignment file. For example: 

     [FILES]
    ; All forms compiled into a ZIP archive
    *.frm        =   myforms.zip:*.frm
    ; All xml files are imported from the sources ZIP in
    ; the installation directory
    umeta.xml    =   usys:..\sources\sources.zip:umeta.xml
    usource.xml  =   usys:..\sources\sources.zip:usource.xml
    udefault.xml =   usys:..\sources\sources.zip:udefault.xml

![Note icon](../images/note_icon.gif)Note: Proc statements and functions for managing local files ignore file redirections in the assignment file. For more information, see Proc for File System Management.

**Related Information**  

Standardized vs. Classic Deployment

[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.")

[[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.")

[$RESOURCES_OUTPUT](RESOURCE_OUTPUT.md "Specifies the location to which Uniface compiles objects during development, and from which objects are read by the Development Environment in test mode and by the Debugger.")