[📋 Table of Contents](../toc.md)

---

# Uniface Mobile Apps

A Uniface mobile app consists of a native shell that wraps a web-based user interface provided by dynamic server page (DSP) components. The app can access the device functions it needs (such as camera and geolocation) via JavaScript APIs provided by Cordova plugins. 

This type of architecture is commonly know as a hybrid app. It enables you to develop the same code for all platforms, but take advantage of native functionality. 

Figure 1. Uniface Mobile App Architecture  

![Architecture of a Uniface mobile app](../images/mobileAppArch.png)

As with all Uniface applications, mobile app development starts with modeling the application data, and then creating components to display and manipulate the data and implement other application behavior. 

## User Interface Provided by DSPs

Because Uniface mobile apps are essentially web applications that are specially designed and embedded into native app shell, the components used are DSPs. Uniface mobile apps therefore have the same basic infrastructure and communication as Uniface web applications. For more information, see [Dynamic Server Pages for the Mobile Devices](dspsForMobile.md "Dynamic server page \(DSP\) components enable you to develop responsive user interfaces for web applications and mobile apps."), [Dynamic Server Pages](DynamicServerPages.md "Dynamic Server Pages\(DSP\) components define the user interface of web pages that can be incrementally and dynamically updated. They can be used in rich interactive web applications and in cross-platform mobile apps."), and [Client-Server Communication in DSPs](HttpDspProcessing.md "At runtime, dynamic server pages are split into a non-persistent server layer that generates HTML, CSS, and JavaScript, and a client layer that handles user input and synchronisation with the server layer. Communication between the client and server layers is asynchronous, via HTTP requests and responses over the internet.").

However, Uniface provides a special layout framework for use in DSPs that are created for mobile apps. Each mobile platform has its own user interface and interaction conventions, which affect the layout of a mobile application. The Mobile App Layout is a framework that maps HTML elements in a DSP layout to generic layout definitions. It controls how the page content, menus, and navigation tools are rendered on multiple devices. For more information, see [Mobile App Layout](mobileAppLayouts.md "Each mobile platform has its own user interface and interaction conventions, which affect the layout of a mobile application. The Mobile App Layout is a framework that maps HTML elements in a DSP layout to generic layout definitions.").

By default, most DSP widgets are HTML5 controls which can be rendered differently, depending on the browser and the device. This makes it possible for a single widget, such as a date picker, to be displayed using the native appearance typical of Android or iOS operating systems. 

## Native Functionality Accessed with JavaScript

DSPs that run on a mobile app can access device features such as a screen orientation, barcode scanner, or contacts using JavaScript APIs that are provided by Cordova plug-ins. Uniface supports a selected set of the many Cordova plugins that are available. For more information, see [Apache Cordova Plugins](apacheCordovaApis.md "Apache Cordova is a set of device APIs that allow a mobile app developer to access native device function such as the camera or screen orientation from JavaScript. Uniface supports a selected set of these plugins,").

Every Uniface mobile app automatically includes a JavaScript plugin that enables you to retrieve and display license information for third-party libraries, such as Cordova, that are built into the app. For more information, see Uniface System Information Plug-in.

## App Build Definition Provided by a Mobile Startup Shell

To define the target platforms and contents of the app, you need to create a mobile startup shell. This is a collection of properties that specify (among other things) the app name, initial DSP, images for icons and splash screens, Cordova plugins, and target mobile platforms (Android, iOS, or both). Unlike other types of startup shell, it does not generate an executable .aps file. 

Instead, it is submitted to the Buildozer web service, which uses the provided information to assemble the correct versions of the required third-party libraries, integrate the Uniface resources, and generate the native app. For more information, see [Startup Shells for Mobile Apps](appShellForMobile.md "When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets.").

For each operating system, the build service generates two downloadable packagesa Test app that can be used for testing and debugging, and a non-debuggable Production app that can be uploaded to the respective app stores. 

**Related Information**  

[Developing a Mobile App](developingMobileApps.md "Uniface's mobile solution is based on web technologies, so mobile development starts with creating a responsible web application that is tailored to possibilities and limitations of mobile devices.")