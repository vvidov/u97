[📋 Table of Contents](../toc.md)

---

# Registering Type Libraries

For COM clients to locate and load an object, you need to register the objects class in the Microsoft Windows Registry. 

The type information for the class is not copied to the Registry, but there are entries in the Registry that point to the type library file within the COM Interface DLL. These same entries indicate how to start the class server. When the COM Interface DLL is copied to a runtime workstation, you need to register the type library explicitly.

  1. Use the standard Microsoft Windows regsvr32.exe program to register the required type library. 

For example:
         
         regsvr32 servs.dll

  2. To unregister a type library, use the /u switch. 

For example:
         
         regsvr32 /u servs.dll

  3. Create configuration definitions in the Registry using the Uniface COM Configuration utility. 

     1. To start the utility, choose Uniface COM Configuration  from the Windows Start menu, or run ucomcfg.exe.

     2. Click New and provide a name for the definition.

     3. Set the values for the configuration files and directories required by the application. For more information, see Settings for Selected Configuration Definition.

     4. Click OK or Apply to save the definition.

![Note icon](../images/note_icon.gif)Note: For deployment within large organizations, .reg (registry) files can be used, or a third-party installation tool.