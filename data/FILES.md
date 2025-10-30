[📋 Table of Contents](../toc.md)

---

# [FILES]

Settings in the [FILES] section direct non-DBMS files to their actual location. 

LogicalFilename {=} {$Path | USYSLogical :} ActualFilename

## Arguments

  * LogicalFilenamelogical name used by Uniface. Wildcards are allowed in LogicalFilename.

  * $Pathname of a network path, a user-defined path that redirects to a network path, or an environment variable that redirects to a physical path. The path can be to a ZIP archive. 

  * USYSLogical For more information, see [USYS Path Logicals](USYS_PathLogicals.md "USYS path logicals can be used in assignment files and Proc to direct files to specific locations, without having to explicitly specify the complete path each time.").

  * ActualFilenameactual file name. For every wildcard in LogicalFilename, a corresponding wildcard in ActualFilename must be provided.

## Description

Use the [FILES] section to identify any non-DBMS files that are required by the application, and their locations. 

For the standardized deployment strategy, this section only needs to list files that are not controlled by Uniface, such as HTML and text files. In this case, the assignment file contains a [RESOURCES] section, and Uniface ignores any file redirections for its resource files in the [FILES] section. However, setting [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.") to resources_excluded forces Uniface to locate components using settings in the [FILES] section.

For the classic deployment strategy, the [FILES] section should specify the location of Uniface applications files such as startup shells, components, DOL and URR files, and any other non-DBMS files.

## Example: File Assignments with Wildcards

The following example assignment file specifies that files that match the profile a_*.* are redirected to the network path $tcp, except for file a_myfile.xml, which is redirected to the file c:\leda\xml\myfile.xml: 

     [FILES]
    a_myfile.xml = c:\leda\xml\myfile.xml
    a_*.* = $tcp:a_*.*

## Example: File Assignments to ZIP Archives

Assignment file redirections accept ZIP archive definitions, where for example a file defined in the left part is redirect to a ZIP in the right definition of the assignment file. For example:

     [FILES]
    ; All forms compiled into a ZIP archive
    *.frm        =   myforms.zip:*.frm
    ; All xml files are imported from the sources ZIP in
    ; the installation directory
    umeta.xml    =   usys:..\sources\sources.zip:umeta.xml
    usource.xml  =   usys:..\sources\sources.zip:usource.xml
    udefault.xml =   usys:..\sources\sources.zip:udefault.xml

## Example: File Assignments for Development Project (Classic)

The following example assignment file shows a typical definition that you might use in your project assignment file if you are using mixed storage instead of resources files for compiled objects. It specifies that Uniface files (the logical names of Uniface files are always prefixed by usys:) are redirected to the Uniface installation, project-related application files, including uobj.dol, udesc.urr, and userver.aps, are redirected to the directory application, log files are redirected to the directory log, and Proc listing are redirected to the directory listings. In this example, application, log, and listings are subdirectories of your project directory . Other files are redirected to your project directory:

     [FILES]
    usys:uobj.dol = application\uobj.dol
    usys:udesc.urr = application\udesc.urr
    usys:userver.aps = application\userver.aps
    usys:*.* = usys:*.*
    *.frm = application\*.frm
    *.svc = application\*.svc
    *.rpt = application\*.rps
    *.aps = application\*.aps
    *.ssv = application\*.ssv
    *.esv = application\*.esv
    *.usp = application\*.usp
    *.log = log*\.log
    *.apslst = lst\*.apslst
    *.cptlst = lst\*.cptlst
    *.menlst = lst\*.menlst
    *.prclst = lst\*.prclst
    *.* = *.*

## Example: File Redirections With $RES

The following assignment instructs Uniface to locate text files in a zip file whose location is specified by the [RESOURCES] section.

     [FILES]
    *.txt $RES:mytext.zip
    
    [RESOURCES]
    c:\MyApp\myapp.uar
    c:\MyApp\mytext.zip

**Related Information**  

[Standardized vs. Classic Deployment](ResrouceBasedDeployment.md "Uniface provides two ways for deploying applications. By default, the standardized approach is used, but if required, the classic deployment approach is still available.")

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")

[File Assignments and Redirection](Non_DBMS_assignments.md "Non-DBMS files can include Uniface application resource files \(such as UAR, DOL, URR, and XML files\) that Uniface controls, as well as non-Uniface files \(such as HTML files and text files\) that may be used by the application. Uniface finds these files using locations listed in the \[RESOURCES\] assignment file section, and/or by file assignments in the \[FILES\] section. File assignments in the \[FILES\] section can be used to redirect non-DBMS files to other locations.")

[[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")