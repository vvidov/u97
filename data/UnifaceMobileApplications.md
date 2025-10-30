[📋 Table of Contents](../toc.md)

---

# Developing for Windows CE 

To build Uniface applications that can be installed and deployed on mobile devices that run Windows CE, such as Pocket PCs running Microsoft Windows Mobile 5, you can use Form components to provide the user interface. 

![Note icon](../images/note_icon.gif)Note: For information on developing mobile apps for Android, iOS, and Windows Phone, see [Developing Mobile Apps](aboutMobileCrossPlatform.md "Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices.")

Applications that run on mobile devices have the following characteristics and limitations:

  * Small screen with specialized layoutto make the best use of the limited screen real estate on a mobile device, components need to be specially designed to smaller dimensions. Other issues that come into play on mobile devices are the use of stylus and programmable keys to provide input, the difficulties of entering large amounts of data using a small device keyboard or onscreen keyboard, changes in orientation, specialise menu styles, and so on.

  * Alternative inputmobile devices support a stylus, on-screen keyboard, and specialized programmable keys. The operating system handles the input of course, but the application determines which keys do what. For example, there is no numeric keypad on mobile devices, so the Uniface GOLD key is mapped to Shift Enter.

  * Limited memorythe available memory on a mobile device is limited, so the application needs to be able to reserve, allocate, and free enough memory to run successfully

  * No hard diska mobile device has no hard disk, so its built-in data storage is limited. 

To help you address these issues, Uniface provides:

  * Assignment setting for controlling memory allocation ([$MEMORY](MEMORY.md "Control memory allocation for Uniface application."))

  * Initialization settings for assigning hot keys and controling and message line display ([[hotkeys]](_HOTKEYS__AEAB5C00DD9B11E818124E686FF41EC0.html "The \[hotkeys\] section specifies the programmable keys or buttons that Uniface should intercept, and assigns an action to the key. To program buttons on a Windows Mobile device, use the Uniface Setup control panel program. This program creates entries under the \[hotkeys\] registry key.") and [MsgLines](MSGLINES.md "The number of messages remembered by the message \(status\) line."))

  * Database connectors for mobile-compatible databases: 

    * [DB2 Everyplace](DB2_Everyplace.md "The DBE connector enables you to integrate DB2 Everyplace databases with Uniface.")

    * [EDB](EDB_intro.md "EDB \(Embedded Database\) databases are native to Windows Mobile 5.0 and higher. Most Windows Mobile applications such as Contacts and Calendar store their data in EDB databases.")

    * [Microsoft SQL Server Mobile/Compact Edition](MS_SQL_CE.md "The Microsoft SQL Server Mobile connector enables you to integrate Microsoft SQL Server Compact and Microsoft SQL Server Mobile databases with Uniface.")

    * [Oracle Lite](ORL_Intro.md "The ORL \(1.0\) connector enables you to integrate Oracle Lite databases with Uniface.")

    * [Sequential](SEQ_Intro.md "The SEQ DBMS connector enables you to integrate Sequential databases with Uniface.")

    * [SQLite](SLE.md "The SLE database connector enables you to integrate SQLite databases with Uniface.")

  * Wireless communication support via WiFi and Bluetooth

The documentation in this collection provides detailed information about developing and deploying Uniface applications on Windows CE devices. For 

## Additional Information

For more information on designing mobile applications, see the Microsoft Windows Mobile and MSDN web sites, including: 

  * Best Practices for Developing Windows Mobile-based Applications

  * Getting Started with Windows Mobile Application Development

**Subtopics**

  * [User Interface Features Supported in Windows CE](MobileSupportedUIFeatures.md)  
Most standard features for creating a client/server user interface are supported for Windows CE.
  * [Memory Management for Windows CE Devices](MobileMemoryMgt.md)  
The memory available to applications on Windows Mobile 5.0 is limited. In designing mobile applications, you need to understand Uniface's default memory allocation, and how you can configure it to meet your application requirements.
  * [Windows CE Database Access](MobileDatabaseAccess.md)  
Uniface applications on Windows CE devices can access data on a local database located on the device itself, or on a remote database that is accessible via a wireless connection or a cradle. Typically, local databases can be synchronized with a remote database.
  * [Application Resources for Windows CE Deployment](ResourceFilesForMobileDeployment.md)  
When deploying on mobile devices, it is helpful to understand which Uniface and application files are required and what the preferred target location is on the mobile device.
  * [Developing Applications for Windows CE](developingMobileApplications.md)  
Microsoft Windows CE is a deployment platform only, so developing a Uniface application is the same as developing a client/server application. The restrictions imposed by mobile devices add constraints that you need to work within, and require additional testing to ensure that the user interface works properly.
  * [Testing and Debugging Applications on Windows CE](testingMobileApps.md)  
You can test the basic functionality of a mobile application in the Uniface Development Environment, just as you would any other client/server application. You should also test the application in an emulator and/or an actual device to ensure that everything works as you expect it to.
  * [Deploying Windows CE Applications](deployingMobileApps.md)  
You can deploy a Uniface mobile application using the standardized approach or the classic approach. With either approach, you can also create a CAB file, which can be installed on the device using ActiveSync.