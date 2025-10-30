[📋 Table of Contents](../toc.md)

---

# Uniface COM Configuration Utility

Use the Uniface COM Configuration utility to configure the COM connector or create COM definitions for specific applications.

## How to

  * To start the utility, choose  COM Configuration  from the Uniface group in the Windows Start menu, or run ucomcfg.exe.

  * To configure the COM connector, set the Global Uniface COM settings. For more information, see [Configuring the COM Connector](configure_the_COM_driver.md "The COM connector provides full COM connectivity for Uniface applications.").

  * To create a COM configuration definition:

    1. Click New and provide a name for the definition.

    2. Set the values for the configuration files and directories required by the application. 

    3. Click OK or Apply to save the definition.

For more information, see [Enabling COM Call-In](EnablingCOMCall_In.md "For a COM client to use Uniface services it needs to know the components interface definitions. These are contained in a standard Microsoft Windows type library, which is contained in a standard Microsoft Windows self-registering DLL. The type library DLL must be installed on the client workstation and the clients Registry settings must point to the server workstation.") and [Registering Type Libraries](Register_COM_interface_DLLs.md "For COM clients to locate and load an object, you need to register the objects class in the Microsoft Windows Registry.").

## Fields

  * [Configuration Definitions](uComCfg_configDefinitions.md "Create and edit configuration definitions for specific applications.")

  * [Settings for Selected Configuration Definition](uComCfg_ConfigFilesDirs.md "Specify the files and directories required by the Uniface application that COM connector needs to access.")

  * [Global Uniface COM Settings](uComCfg_globalComSettings.md "Specify global options for the COM connector.")