[📋 Table of Contents](../toc.md)

---

# Configuring the SOAP Connector

To use Uniface functionality for web services call-out, you need to choose a Uniface SOAP connector and configure it. 

The Uniface SOAP U1.0 and U2.0 connectors support different binding styles. For more information, see WSDL. 

  1. To use SOAP connector U2.0, ensure that the following setting is present in the client assignment file:
         
         [DRIVER_SETTINGS]
         SOP U2.0

  2. Alternatively, to use the SOAP connector U1.0:

     1. Install the Microsoft SOAP Toolkit from the Microsoft Web site.

     2. Ensure that the following setting is present in the client assignment file:
            
            [DRIVER_SETTINGS]
            SOP U1.0

  3. Optionally, specify connector options and call-out component parameters:

     1. In the [DRIVER_SETTINGS] section, specify connector-wide options for the SOAP connector using the USYS$SOP_PARAMS setting. 

     2. In the [SERVICES_EXEC] section, specify parameters for specific components that will be executing call-out to Web services. 

Settings in the [SERVICES_EXEC] section override the corresponding connector options specified in the [DRIVER_SETTINGS] section. The connector options in USYS$SOP_PARAMS cannot be nullified; they can only be overridden with another value. 

![Note icon](../images/note_icon.gif)Note: If your SOAP service uses entity or occurrence parameters, it is not possible to reassign it to another application in the [SERVICES_EXEC] section. For more information, see [[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.").

  4. To call out to web services from a Uniface Server, add the /su switch in the Uniface Server's UST in the Uniface Router's assignment file. 

This prevents problems with permissions. The /su switch causes the Uniface Server to start in the environment of the user rather than in the environment of the Uniface Router.

**Related Information**  

SOAP Connector Options

[Call-Out from Uniface to a Web Service](Call_out_from_UNIFACE_to_a_Web_service_1.md "A Uniface application can call a Web service via the Uniface SOAP connector.")

[[DRIVER_SETTINGS]](_DRIVER_SETTINGS__1B9CD354671215F8CAC4363E06C05BBE.html "The \[DRIVER_SETTINGS\] section specifies the connector version and connector options for database parameters. The options available depend on the connector in use.")

[[SERVICES_EXEC]](_SERVICES_EXEC__247521D96FC6A700A8550735B0395C80.html "Use assignments in the section \[SERVICES_EXEC\] to direct the execution of service components to a network path, COM, or SOAP connector, and to redefine the behavior of COM and SOAP connectors for specific components.")

/su