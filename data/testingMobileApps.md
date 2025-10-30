[📋 Table of Contents](../toc.md)

---

# Testing and Debugging Applications on Windows CE

You can test the basic functionality of a mobile application in the Uniface Development Environment, just as you would any other client/server application. You should also test the application in an emulator and/or an actual device to ensure that everything works as you expect it to.

  1. Test and debug using the Development Environment and Uniface Debugger. For more information, see [Testing Windows CE Applications in the Development Environment](testingMobileAppsInUDE.md "You can test application functionality in the Development Environment, but the look and feel is very different so user interface testing must occur on the mobile device itself.").

Ensure that the application runs correctly on the PC before testing on an emulator or device. Except for mobile-specific functionality, such as access to mobile databases (such as EDB, Oracle Lite, and so on) and the GUI, it is easier to debug applications in the Development Environment or using the Uniface Debugger than it is on mobile devices. Make sure everything is working here first before testing your application on a device or emulator.

If your application is intended for use with a mobile-specific database, direct the output to another database while testing on the PC. The mobile database connectors are only available in the mobile Uniface installation. For more information, see [Windows CE Database Access](MobileDatabaseAccess.md "Uniface applications on Windows CE devices can access data on a local database located on the device itself, or on a remote database that is accessible via a wireless connection or a cradle. Typically, local databases can be synchronized with a remote database.").

  2. To make debugging on a mobile device or emulator easier, direct the output of the transcript window and message line to a log file. 

For example, include the following settings in the assignment file:
         
         [SETTINGS]
         $putmess_log_file        ..\messages.txt
         $transcript_log_file     ..\transcript.txt

  3. Test the application on a mobile device running Windows Mobile 5.0 by deploying it. For more information, see [Deploying Windows CE Applications](deployingMobileApps.md "You can deploy a Uniface mobile application using the standardized approach or the classic approach. With either approach, you can also create a CAB file, which can be installed on the device using ActiveSync.").

Alternatively, you can also use the Windows CE Device Emulator to test on the PC. For more information, see [Running Applications on the Windows CE Device Emulator](testingMobileAppsInEmulator.md "Running a Uniface Mobile application on an emulator requires you to deploy your application similar to the way you would on a real device. You can deploy the application using the standardized deployment approach or the classic approach.").

  4. If nothing appears to happen when you start your application on a mobile device or emulator, check the transcript window (or the log file, if you specified one).

The transcript window may not automatically get focus. To display it, choose Settings, go to the System tab, choose Memory, and clik the Running Programs tab. 

  5. If the application starts but does not respond correctly, examine the error messages in the message line. If you have configured the application to hide the message line using the MSGLINES=0 setting, you should log the messages in a file.

  6. If you don't get enough information from the messages, increase the message level using $IOPRINT or /pri.

**Subtopics**

  * [Testing Windows CE Applications in the Development Environment](testingMobileAppsInUDE.md)  
You can test application functionality in the Development Environment, but the look and feel is very different so user interface testing must occur on the mobile device itself.
  * [Running Applications on the Windows CE Device Emulator](testingMobileAppsInEmulator.md)  
Running a Uniface Mobile application on an emulator requires you to deploy your application similar to the way you would on a real device. You can deploy the application using the standardized deployment approach or the classic approach.

**Related Information**  

[Testing and Debugging](Compiling_testing_and_debugging.md "Uniface enables you to test and debug individual components or entire applications.")