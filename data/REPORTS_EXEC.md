[📋 Table of Contents](../toc.md)

---

# [REPORTS_EXEC]

Assignments in the section [REPORTS_EXEC] direct the execution of report components to a network path specified in the [PATHS] section. The report component is then executed by the Uniface server identified by the UST in the path definition. 

ReportComponentName {=} $Path:*

## Arguments

  * ReportComponentName is the component name (not the instance name) of the report component to be executed remotely. Wildcards are allowed in ReportComponentName.

  * $Path is the name of the path that leads, via a network connector, to a Uniface server.

The following example assignment file redirects reports whose component names match the profile RPT_* to a remote application server on path $asv:

    [REPORTS_EXEC]
    RPT_* = $asv:*

**Related Information**  

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")