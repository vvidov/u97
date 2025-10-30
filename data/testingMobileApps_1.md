[📋 Table of Contents](../toc.md)

---

# Testing and Debugging Mobile Apps

You can test and debug the dynamic server pages (DSPs) that make up the embedded web application using the Uniface Debugger and browser-based debugging tools. However, to test and debug features that access mobile device functionality you should install the app on emulators or simulators, and at least some actual devices.

## Testing and Debugging DSPs

Uniface provides the following options for testing DSPs:

  * Test the application first as a responsive web application. For more information, see [Debugging in a Web Environment](Debugging_in_a_Web_environment.md "Debugging in a Web environment requires special techniques because there is no continuously running Uniface application to which the Uniface Debugger can be connected. For each HTTP request, Uniface starts an instance of the requested server page, and terminates it after the request is handled.").

  * Using the browser of a mobile device, you can validate the DSPs on a mobile device. However it is not possible to test device-based functionality in this way. For more information, see [Testing DSPs on Mobile Devices](testingDspsOnMobileDevices.md "During development you can test the user interface on mobile devices by scanning a QR code for the URL of the dynamic server page.").

  * To test functionality that uses features of the native device such as the camera or location, test the app using the Uniface Previewer app on target mobile devices. For more information, see Testing DSPs in the Uniface Previewer App.

## Testing Apps on Emulators, Simulators, and Devices

The build process generates two versions of each appa development version that can be debugged using development tools in browsers, and a non-debugable version for distribution. 

With the number of mobile devices available today, it is not realistically possible to test your app on every device. There are both open source and commercial emulators and/or simulators that enable you test and debug your app on a variety of virtual devices. Of course, you will also want to test your app on a selection of target devices.

For example:

  * For Android, the Android SDK includes emulators for all current Android versions. It also enables you to create keystores (needed to sign apps) using Android Studio. 

  * For iOS, Apple Xcode includes an iOS simulator for testing and debugging apps on a variety of devices.

![Note icon](../images/note_icon.gif)Note: The Safari browser is only supported on Apple computers and devices, and Xcode is available only for Macs. There are few iOS emulators or simulators available for Windows and they do not support debugging.

  * HockeyApp is an app distribution tool that enables your testers to download apps onto devices, just as they would from a commercial app store.

**Subtopics**

  * [Testing DSPs on Mobile Devices](testingDspsOnMobileDevices.md)  
During development you can test the user interface on mobile devices by scanning a QR code for the URL of the dynamic server page.
  * Testing DSPs in the Uniface Previewer App  
Use the Uniface Previewer app to preview and test your app on real devices without having to go through the deployment process.