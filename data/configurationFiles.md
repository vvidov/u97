[📋 Table of Contents](../toc.md)

---

# Configuration Files

Uniface configuration files include assignment files, initialization files, and web application files.

  * Assignment files (*.asn) contain settings that establish the location, language, and defaults for the application. Usually, each Uniface application has its own assignment file, but files can be named, organized, and chained to suit organization's requirements.

  * Initialization files (*.ini) contain settings that determine the GUI resources and language settings to use for the client application. Some GUI features are dependent on the current operating system. They enable the user to set user interface defaults. 

  * Web application files (web.xml) contain settings that configure the WRD servlet used to execute Uniface Web applications. 

![Note icon](../images/note_icon.gif)Note: The Uniface Development Environment is a Uniface application, so you can use its assignment and initialization files to customize your development environment.

By default, most configuration files are located in the \common\adm and \uniface\adm directories of the Uniface installation.

## Uniface Configuration Files

The following tables list the most commonly used assignment files. These can edited to suit your own environment or used as a model for creating the configuration files required for your application. 

When starting Uniface applications, you need to specify the location of its configuration files using the /adm command line switch. 

Table 1. General Configuration Files. 

The following files are located in the UnifaceInstallDir\common\adm directory.

File |  Purpose  
---|---  
dbms.asn |  Defines the database driver and default paths for the Development Repository  
usys.asn |  Defines the language and the location of components used by the Uniface via the USYS environment variable.   
urouter.asn |  Defines the Uniface servers that the Uniface Router is responsible for.   
usys.ini |  Defines logical paths and Windows-specific initialization settings for the Uniface applications and servers.  
  
Table 2. Development Environment Files. 

The following files are located in the UnifaceInstallDir\uniface\adm directory.

File |  Purpose  
---|---  
idf.asn |  Defines the settings and logicals for the Uniface Development Environment  
udbg.asn |  Defines the settings for the Uniface Debugger.   
userver.asn |  Defines the settings for the Uniface Server.  
wasv.asn |  Defines the settings for the Uniface Web Application Server used for testing.  
uproperties.ini |  Defines the logical to physical widget mappings for Dynamic Server Page widgets.  
usys.ini |  Defines logical paths and Windows-specific initialization settings for the Uniface IDE.  

**Related Information**  

[Assignment Files](Assignment_file.md "A Uniface assignment file contains one or more assignment settings, which determine the environment of a Uniface application and control aspects of its behavior. Assignment settings can determine the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

Initialization Settings and Files

[Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.")

Configuration Settings: Initialization

Configuration Settings: Uniface Servlet

usys.ini

web.xml