[📋 Table of Contents](../toc.md)

---

# Apache Cordova Plugins

Apache Cordova is a set of device APIs that allow a mobile app developer to access native device function such as the camera or screen orientation from JavaScript. Uniface supports a selected set of these plugins,

To include a plugin in a Uniface mobile app, select it in the Phonegap Plugins property of the mobile application shell.

You can invoke these APIs using JavaScript in the DSP's web triggers.

![Note icon](../images/note_icon.gif)Note: For the supported versions of Android, iOS, Cordova, and plug-ins, see the Mobile Availability Matrix.

Table 1. Plugins Supported in Uniface Mobile Apps Plugin  |  Description   
---|---  
Barcode Scanner  |  Scan different types of bar codes using the device's camera and get the metadata encoded in them for processing within your application. For more information, see <  
Cache  |  Manage the application cache clean. For more information, see <  
Camera  |  Capture a photo using the device's camera, and choose images from the device's image library. For more information, see <  
Contacts  |  Work with the device's contacts database. For more information, see <  
Geolocation  |  Get information about the device's location, such as latitude and longitude. For more information, see <  
Globalization  |  Obtain information and perform operations specific to the user's locale, language, and time zone. Enables you to handle the language and locale separately, instead of assuming that they are the same. <  
Keyboard  |  Display and dismiss the device's virtual keyboard. For more information, see <  
Printer |  Print HTML documents using the AirPrint and Android Printing Framework. For more information, see< ![Note icon](../images/note_icon.gif)Note:  This plugin connects and sends data to the printer manager, which defines the printing format, page size, and other print properties. For this plugin to work, the user must ensure the printing from an iOS or Android device is already working in their environment.  
Screen orientation  |  Set or lock the screen orientation. For more information, see <  
SQL Plugin 2 |  Access an SQLite database via the WebSQL API. < This plug-in is automatically built into every Uniface iOS app to enable offline data storage.  
Status Bar  |  Customize the StatusBar. For more information, see <   
Toast message  |  Display a toast message on the screen. For more information, see <  
Uniface System Info |  Retrieve third-party licenses so that they can be displayed to the user.  This plug-in is automatically built into every Uniface mobile app. For more information, see Uniface System Information Plug-in.  

**Related Information**  

APIs: JavaScript

Startup Shells for Mobile Apps