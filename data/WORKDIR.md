[📋 Table of Contents](../toc.md)

---

# WorkDir

Specifies the name of the working directory during the Uniface session. 

WorkDir=DirectoryPath

Default value:  |  C:\Users\UserAccount\Documents\Uniface Version\project (Windows ) or UnifaceInstallDir\common\project  
---|---  
File section:  |  [[paths]](_PATHS__785342FA532BCBD24FFA020DB6AED279.html "The \[paths\] section specifies the locations of various software components.")  
  
## Description

The working directory is the default location to which Uniface compiles components, and writes Proc listings, export files, and so on, unless another location is specified. It overrides the directory specified by the /dir command line switch. 

You can configure Uniface to compile and write to different directories using file redirection or the $RESOURCES_OUTPUT setting. When exporting files, you can override the WorkDir location by providing a full path name. 

If the WorkDir setting is not specified, the project directory (specified by the Project setting) is used. If the specified working directory does not exist, an error message is displayed and application initialization fails.

The value can be read or changed dynamically at runtime using the $setting Proc function.

Microsoft Windows allows you to specify the working directory in the programs Properties, but this is overridden by a WorkDir specification. 

**Related Information**  

[/dir](dir.md "Specify the working directory for a Uniface application.")

[File Assignments and Redirection](Non_DBMS_assignments.md "Non-DBMS files can include Uniface application resource files \(such as UAR, DOL, URR, and XML files\) that Uniface controls, as well as non-Uniface files \(such as HTML files and text files\) that may be used by the application. Uniface finds these files using locations listed in the \[RESOURCES\] assignment file section, and/or by file assignments in the \[FILES\] section. File assignments in the \[FILES\] section can be used to redirect non-DBMS files to other locations.")

[Resources Output Path ($RSO)](CompiledObjectsStorage.md "The location of runtime objects under development is provided by the resources output path \($RSO\). This can be to the file system, or to a mixture of file system and Repository tables.")

[Project](PROJECT.md "Location of the Uniface project directory created during installation.")

[$setting](setting.md "Retrieve, add, or change configuration settings. Depending on the platform, settings may be stored initialization files, assignment files, environment variables, logicals, data areas, or the Windows Registry.")