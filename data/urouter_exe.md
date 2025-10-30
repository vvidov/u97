[📋 Table of Contents](../toc.md)

---

# urouter

Executable file for the Uniface Router.

urouter { /inst= ServiceName...} {/stop|/shut= ServiceName...} {/rem= ServiceName...} {/show= ServiceName...} {/asn=AssignmentFile}

## Switches

  * /asnpath and name of the assignment file. If not specified, the default is InstallationDirectory\adm\urouter.asn. For more information, see [/asn](asn.md "Specify the assignment file used by the application.").

  * /stopFor more information, see [/stop (and /shut)](stop_and_shut.md "Stop a running Uniface Router.").

The following switches work only on Windows platforms:

  * /instFor more information, see [/inst](inst.md "Specify a unique service name by which the Uniface Router should be installed and registered on Microsoft Windows.").

  * /remFor more information, see [/rem](rem.md "Remove a Uniface Router installed as a service on Microsoft Windows.").

  * /showFor more information, see [/show](show_1.md "Show the parameters used by an installed Uniface Router.").

## Description

Use this executable to start and stop the Uniface Router, or install or remove the Uniface Router as a service. By default, it is located in the bin subdirectory.

On Microsoft Windows operating systems that support services, you can use the /inst switch to install multiple Uniface Routers as separate services, each one registered with a unique service name. For more information, see [Installing the Uniface Router as a Service](InstallingURouterAsService.md "On Microsoft Windows, Uniface automatically installs the Uniface Router as a service. You can install additional Uniface Routers as separate services.").

**Related Information**  

[urouter.asn](urouter_asn.md "Assignment file for the Uniface Router. You can use the urouter.asn file to specify settings, paths to connectors, and Uniface Server environment definitions, such as USTs.")

[Uniface Router](UNIFACE_Router.md "The Uniface Router is a multi-threaded process \(urouter\) responsible for interprocess communication in Uniface applications. It listens for requests from Uniface client applications and routes them to the appropriate Uniface Server, and it passes messages between various Uniface applications.")

[Configuring the Uniface Router](Configuring_the_UNIFACE_Router.md "To configure the Uniface Router, you need to edit its assignment file, where you can define the Uniface Servers that the Uniface Router can start, and their configuration parameters.")