[📋 Table of Contents](../toc.md)

---

# Mobile App Development Facilities

As with all Uniface applications, mobile app development starts with modeling the application data, and then creating components to display and manipulate the data and implement other application behavior.

The following special tools and facilities are available for creating mobile apps:

  * Dynamic Server Page (DSP) components to define the user interface and local functionality. DSPs have specialized features to support common mobile layouts.

For more information, see Developing Web Applications and Mobile App Layout.

  * Mobile startup shells to define the app properties, target devices, and access to native features. It is also possible to define a customized application server for the mobile app backend. For more information, see [Startup Shells for Mobile Apps](appShellForMobile.md "When you develop a mobile app, you need to define a mobile startup shell. This is a development object that defines the properties for an app that can be deployed on mobile devices such as phones and tablets.") and [Startup Shells for Application Servers](apsForServers.md "A server shell defines the behavior of an application server, which is responsible for executing remote components such as server pages and services.").

  * Integration with a cloud-based build service called Buildozer, which builds test and release versions of the app for each selected mobile platform. For more information, see [Buildozer](buildozer.md "Buildozer is a build automation and deployment tool for mobile developers. Uniface integrates with Buildozer so that you can build the required app packages for the mobile apps you create with Uniface.").

  * A simple mobile app that can be used to preview and test DSP components on mobile devices. This can be also be useful for testing adaptive web layouts. For more information, see Uniface Previewer App and Testing DSPs in the Uniface Previewer App.

  * Support for selected JavaScript plug-ins that access device features, such as the camera and geolocation. For more information, see [Apache Cordova Plugins](apacheCordovaApis.md "Apache Cordova is a set of device APIs that allow a mobile app developer to access native device function such as the camera or screen orientation from JavaScript. Uniface supports a selected set of these plugins,").

  * The Uniface System Information Plug-in, which enables you to retrieve and display license information for third-party libraries that are built into the app. For more information, see Uniface System Information Plug-in.