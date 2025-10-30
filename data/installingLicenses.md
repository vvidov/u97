[📋 Table of Contents](../toc.md)

---

# Installing Uniface Licenses on Windows CE Devices

The appropriate Uniface Licenses must be installed on the mobile device or emulator before you can run Uniface. This is handled by the Distributed License Management (DLM). For details on installing and using DLM, consult the DLM documentation.

To install these licenses:

  1. Ensure that DLM is installed on your PC or server.

  2. Ensure that your device or emulator is cradled.

  3. Start DLM LicenseSync. 

You can start this from Mobile Device Center (Tools ► Advance Tools ► LicenseSync ► ) or from the Start menu

  4. If the licenses are loaded from a server, start DLM and borrow the licenses you require. You need:

     * UWCEWindows CE

     * UCLIENT Uniface Client

     * UCLTSRVClient Remote Server Connector 

     * UCLTSRVDBClient Remote Data Connector

     * Database connector license for the database you are using; one or more of:

       * UDBEDB2 Everyplace 

       * UEDBWindows Local Embedded Database

       * UMSMMicrosoft MS-SQL Mobile

       * UORLOracle Lite

For remote server access, the USRVWCE license must be available on the host where the Uniface Router is located. If this license is not installed, any attempts to access the server will result in -31 being returned in $status. 

  5. If the licenses are available in a license file, choose Import to select the source of the licenses.

  6. Select the licenses to add and click Add.