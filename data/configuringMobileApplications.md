[📋 Table of Contents](../toc.md)

---

# Configuring Windows CE Applications

To configure mobile applications you need to set assignment and initialization settings.

## Before You Begin

Initialization settings are stored in the registry rather than in usys.ini, so you must have a registry editor available on your mobile device. 

  1. Create an assignment file for your application.

The file should have the same name as the startup shell, but with an .asn extension. For example, myapp.asn.

![Tip icon](../images/tip_icon.jpg)Tip: You can copy or rename the sample.asn, which is located in the uniface\adm directory of your Windows Mobile installation.

  2. Edit this assignment file to add the settings your application requires to find its resources, connect to the database and server, and so. 

The settings you require depend your database and your chosen deployment approach. (Standardized deployment is preferred. For more information, see Deploy Using the Standardized Approach and [Deploy Using the Classic Approach](ClassicDeployment.md). 

     1. Specify the database connector and paths. For example:
            
            [DRIVER_SETTINGS]
            ORL      U1.0
            
            [PATHS]
            $ORL ORL:ORALITEDB:|SYSTEM|
            
            $DEF   $ORL
            $SYS   $DEF
            $UUU   $DEF
            $WFM   $DEF

For more information on the available database connectors, see:

        * DB2 Everyplace

        * EDB

        * Microsoft SQL Server Mobile/Compact Edition

        * Oracle Lite

        * Sequential

        * SQLite

     2. For standardized deployment, set [$SEARCH_RESOURCES](SEARCH_COMPONENTS.md "Specifies the location and search order of application resources.") to resources_only or resources_first, and include a [[RESOURCES]](_RESOURCES_42282142AF0A77ECB8929310CB4C0D67.html "Assignments in the \[RESOURCES\] section identify the locations where Uniface must look for Uniface runtime objects. These are usually UAR files but can also be directories that contain objects in the standardized directory structure. Uniface applications use this section to locate all the objects they need.") section.
            
            [SETTINGS]
            $SEARCH_RESOURCES = resources_only
            
            [RESOURCES]
            ;list of resources, including uar files. For example:
            c:\myapp\myapp.uar

     3. For classic deployment, set $SEARCH_RESOURCES to resources_excluded and list the application files in the [[FILES]](_FILES__A097B5CA084FC4E3FF14603C066412A6.html "Settings in the \[FILES\] section direct non-DBMS files to their actual location.") section.

     4. To control memory allocation, set [$MEMORY](MEMORY.md "Control memory allocation for Uniface application.").

     5. Define other assignment settings you may require. For more information, see [Configuration Settings: Assignment](Assigment_settings_IS.md "Assignment files contain several types of assignment that define the environment for a Uniface application. These assignments include path assignments, DBMS assignments, and system settings.").

  3. Copy the assignment file to UnifaceMobileDir\uniface\adm.

  4. If the application can handle them, program hot keys using the Uniface Setup utility. For more information, see Programming Hot Keys for Windows CE.

  5. If you want to hide the message line to save space, edit the [upi] registry key, setting MsgLines to 0. 

**Related Information**  

[Configuring Applications](configuration_IS.md "Deploying an enterprise application is largely a matter of configuring the environment to ensure that all components are running in the appropriate locations and that Uniface is able to find them. Configuration files ensure that the Uniface runtime environment can locate and initialize the application components correctly.")

Memory Management for Windows CE Devices

Hot Keys on Windows CE Devices

Uniface Mobile Directory Structure