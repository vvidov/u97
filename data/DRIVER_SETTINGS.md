[📋 Table of Contents](../toc.md)

---

# [DRIVER_SETTINGS]

The [DRIVER_SETTINGS] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.

ConnectorMnemonic {=} UConnectorVersion

The syntax for specifying parameters for a connector is:

USYS$ConnectorMnemonic_PARAMS Option1 {, Option2, ... , OptionN} 

## Arguments

  * ConnectorMnemonicthree-character mnemonic for the connector, for example SOL, SYB, TCP, SOP, and so on. 

  * ConnectorVersionversion of the connector, for example U6.0.

  * Optionconnector-specific option.

## Description

You can use the [DRIVER_SETTINGS] setting section to configure the connector itself. To configure access to the connector, you must specify that logon path in the [[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.") section.

For web services, settings in the [SERVICES_EXEC] section can override the SOAP connector options set in [DRIVER_SETTINGS]. 

## Connector Settings

Each assignment can be no longer than one line in the assignment file. For all options, the default action is used by the connector unless specifically overridden by using the appropriate parameter. 

All options have the form Directive = Value. Instead of the equal sign (=), a colon can be used. Multiple settings can be concatenated by comma-separating options. For example: 

     [DRIVER_SETTINGS]
    USYS$SLE_PARAMS = default locking:cautious, stepsize = off

Some connector options are mutually exclusive or will not work together. In this case, the last option specified takes precedence. For example, if you were to specify USYS$MQL_PARAMS blobs:on, segmented fields: off (these switches do the same thing), then support for blobs is turned off.

Table 1. Connector Settings Connector |  Protocol or Database |  Connector Parameters |  More Information  
---|---|---|---  
TCP |  TCP |  USYS$TCP_PARAMS |  [TCP Connector Options](TCP_ConnectorOptions.md "You can assign connector options by setting USYS$TCP_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
SOP |  SOAP |  USYS$SOP_PARAMS |  [SOAP Connector Options](SOAP_options.md "You can set the default SOAP connector options using the USYS$SOP_PARAMS setting in the \[DRIVER_SETTINGS\] section of the assignment file. They can be overridden for specific components in the \[SERVICES_EXEC\]section. and they can be set dynamically using the $signatureproperties Proc function.")  
LDP |  LDAP |  USYS$LDP_PARAMS |  [LDAP Connector Options](LDAPConnectorOptions.md "You can assign LDAP connector options using the USYS$LDP_PARAMS setting in the \[DRIVER_SETTINGS\] section of the assignment file.")  
DB2 |  DB2 |  USYS$DB2_PARAMS |  [DB2 Connector Options](DB2U_ConnectorOptions.md "You can assign connector options by setting USYS$DB2_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file. For all options, the default action is used by the connector, unless specifically overridden.")  
INF |  Informix |  USYS$INF_PARAMS |  [Informix Connector Options](INF_DRIVER_OPTS.md "To set connector options, use the USYS$INF_PARAMS assignment setting in the \[DRIVER_SETTINGS\] section of the assignment file.")  
INS |  Ingres |  USYS$INS_PARAMS |  [Ingres Connector Options](INS_ConnectorOptions.md "You can assign connector options by setting USYS$INS_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
MSS |  Microsoft SQL Server |  USYS$MSS_PARAMS |  [MSS Connector Options](MSS_ConnectorOptions.md "You can assign connector options by setting USYS$MSS_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
MQL |  MySQL |  USYS$MGL_PARAMS |  [MySQL Connector Options](MySQL_DRIVER_OPTS.md "You can assign connector options by setting USYS$MQL_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
OCx |  ODBC |  USYS$ODB_PARAMS |  [ODBC Connector Options](ODBC_ConnectorOptions.md "You can assign connector options by setting USYS$ODx_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
ORA |  Oracle |  USYS$ORA_PARAMS |  [Oracle Connector Options](ORACLE_DRIVER_OPTS.md "To set connector options, use the USYS$ORA_PARAMS assignment setting in the \[DRIVER_SETTINGS\] section of the assignment file.")  
PGS |  PostgreSQL |  USYS$PGS_PARAMS |  [PGS Connector Options](pgsConnectorOptions.md "You can assign connector options by setting USYS$PGS_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
RDB |  Rdb |  USYS$RDB_PARAMS |  [Rdb Connector Options](RdB_DRIVER_OPTS.md "You can assign connector options by setting USYS$RDB_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
RMS |  RMS |  N/A |  N/A  
HAN |  SAP HANA |  USYS$HAN_PARAMS |  [HAN Connector Options](HAN_ConnectorOptions.md "You can assign connector options by setting USYS$HAN_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
SEQ |  Sequential |  N/A |  N/A  
SOL |  solidDB |  USYS$SOL_PARAMS |  [SOL Connector Options](SOLID_DRIVER_OPTS.md "You can assign connector options by setting USYS$SOL_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
SLE |  SQLite |  USYS$SLE_PARAMS |  [SLE Connector Options](SLE_ConnectorOptions.md "You can assign connector options by setting USYS$SLE_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
SYB |  Sybase |  USYS$SYB_PARAMS |  [SYB Connector Options](SYB_DRIVER_OPTS.md "You can assign connector options by setting USYS$SYB_PARAMS in the \[DRIVER_SETTINGS\] section of the assignment file.")  
TXT |  Text |  N/A |  N/A  
  
## Example: Using Oracle Connector

The following example assignment file specifies that the Oracle connector version U6.1 is used, and that its parameters are open cursors 40, dpa:

     [DRIVER_SETTINGS]
    ORA = U6.1
    USYS$ORA_PARAMS = open cursors 40, dpa

## Example: Using the SOAP Connector for Call-Out

The following example assignment file specifies that the SOAP connector version U1.0 is used, and that its parameters are to be used by _all_ components that use the SOAP connector (SOP) executing call-out to Web services. The call-out components will use the current users Microsoft Internet Explorer settings to identify the proxy server, which will be supplied with user name user1 and password password1 for Basic authentication by the proxy server.

     [DRIVER_SETTINGS]
    SOP U1.0
    USYS$SOP_PARAMS = puser=user1, ppass=password1, scheme=B

**Related Information**  

[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")