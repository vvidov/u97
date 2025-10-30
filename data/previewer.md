[📋 Table of Contents](../toc.md)

---

# Uniface Previewer App

The Uniface Previewer is a downloadable app for Android and iOS that consists of a mobile web browser and interfaces to some native device functionality, such as the camera and geolocation. It enables you to preview and test your app on real devices without having to go through the deployment process.

Figure 1. Uniface Previewer App: Start Page  
![Previewer App: Start Page](../images/previewerStartPage.png)

Mobile app development is complex because you need to cater for a large variety of platforms and devices, and you need to be able to test your app on all these devices. By using existing Uniface web technologies, you can develop the mobile app as a web application first. However, mobile apps usually need access to some device functionality too. For example, to respond to screen rotation, you need to be able to access the device's screen orientation.

Deploying mobile apps requires you to wrap the components in a native app shell, set up user accounts and certify your app for target platforms, and so on. 

The Previewer app enables you to bypass this process for testing purposes, so that you can preview and test your dynamic server page components in a native app environment. It also implements a number of Apache Cordova plugins that enable you to use JavaScript to access the following native device functionality:

## Plugins Supported by Uniface Previewer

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
  
For more information, see Testing DSPs in the Uniface Previewer App.