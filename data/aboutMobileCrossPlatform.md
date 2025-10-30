[📋 Table of Contents](../toc.md)

---

# Developing Mobile Apps

Uniface enables you to develop a mobile app using dynamic server pages and a startup shell, and then build it into deployable apps for Android and iOS devices. 

Using Dynamic Server Page components, you can create a browser-based user interface that can be used on multiple platforms, so you don't have to create native interfaces for each operating system. You can access native device functionality such as the camera, geolocation, or contacts via JavaScript APIs provided by Cordova Plug-ins.

To build apps for one or more target platforms, Uniface integrates with a cloud-based build service called Buildozer. During development, you create a Uniface startup shell that defines the properties, URLs, images, and plug-ins required by the app. This information is then submitted to the build service, which assembles the correct versions of all the operating systems, plug-ins, code, resources, and certificates it needs to build the app for the target platforms. 

You can then download the apps for submission to a public app store such as the Apple App Store for iOS apps or Google Play Store for Android apps, or to an enterprise app store.

Figure 1. Mobile App Build Process  
![Build process of a Uniface mobile app](../images/mobileBuildProcess.png)

![Note icon](../images/note_icon.gif)Note: For the supported versions of Android, iOS, Cordova, and plug-ins, see the Mobile Availability Matrix.

**Subtopics**

  * Uniface Mobile Apps  
A Uniface mobile app consists of a native shell that wraps a web-based user interface provided by dynamic server page (DSP) components. The app can access the device functions it needs (such as camera and geolocation) via JavaScript APIs provided by Cordova plugins. 
  * Mobile App Development Facilities  
As with all Uniface applications, mobile app development starts with modeling the application data, and then creating components to display and manipulate the data and implement other application behavior.
  * Requirements for Mobile App Development  
Uniface takes away a great deal of the complexity of developing mobile apps for Android and iOS devices. However, there are some issues that you will need to manage and address yourself, especially before publishing your app to an app store. 
  * Dynamic Server Pages for the Mobile Devices  
Dynamic server page (DSP) components enable you to develop responsive user interfaces for web applications and mobile apps.
  * Startup Shells for Mobile Apps  
When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets. 
  * Resource Bundle for Mobile Apps  
Mobile apps typically have an icon that represents the app on each mobile device and a splash screen that is displayed when it is started. These are platform-specific resources that must be built into the app. The images used for icons and splash screens are delivered as a resource bundle when the mobile app shell is submitted to Buildozer.
  * Uniface System Information Plug-in  
The Uniface System Information plug-in is automatically bundled into every Uniface mobile app. You can use it to retrieve included third-party licenses so that they can be displayed to the user.
  * Uniface Previewer App  
The Uniface Previewer is a downloadable app for Android and iOS that consists of a mobile web browser and interfaces to some native device functionality, such as the camera and geolocation. It enables you to preview and test your app on real devices without having to go through the deployment process.
  * Developing a Mobile App  
Uniface's mobile solution is based on web technologies, so mobile development starts with creating a responsible web application that is tailored to possibilities and limitations of mobile devices. 
  * Testing and Debugging Mobile Apps  
You can test and debug the dynamic server pages (DSPs) that make up the embedded web application using the Uniface Debugger and browser-based debugging tools. However, to test and debug features that access mobile device functionality you should install the app on emulators or simulators, and at least some actual devices.