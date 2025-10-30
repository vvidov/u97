[📋 Table of Contents](../toc.md)

---

# Developing a Mobile App

Uniface's mobile solution is based on web technologies, so mobile development starts with creating a responsible web application that is tailored to possibilities and limitations of mobile devices. 

## Before You Begin

To build mobile apps, you need to set up a master account with Buildozer. You can do this from with the Uniface Development Environment when defining a startup shell. For more information, see [Create Buildozer Accounts](creatingBuildozerAccounts.md "To build Uniface mobile apps, your organization must have a master Buildozer account. This account can be used to invite individual developers to use the account for mobile app development.").

To create certificates, sign apps, and submit them to the app stores, you need to set up developer accounts with Apple and Google. For more information, see [Create a Java Keystore](creatingAndroidKeystores.md "A Java KeyStore \(JKS\) is a repository of security certificates. It is required when building mobile apps for Android and for web security encryption.") and [Create Certificates and Provisioning Profiles for iOS](creatingAppleCertifcates.md "When you build mobile apps for iOS devices, you need to supply a signing certificate, provisioning profiles, and an app ID.").

For more information, see Requirements for Mobile App Development.

  1. Model the application data and default behavior. For more information, see Modeling Applications.

  2. Construct one or more DSPs that use the mobile app framework to define headers, footers, menus and navigation tools. For example, you can define: 

     * One DSP to serve as the main user interface of the app. It could contain two DSP container fields that are bound to the header and content of the Mobile App Layout. For more information, see Mobile App Layout.

     * Other DSPs that contain the content to be displayed in the main DSP. 

For more information, see [Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md "Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.").

  3. Program the application behavior using Proc for server-side code, and JavaScript for client-side code. 

To address Uniface objects, use the Uniface JavaScript API. For more information, see Programming in Uniface and APIs: JavaScript.

To address mobile device functionality, you can use selected Apache Cordova APIs. For more information, see [Apache Cordova Plugins](apacheCordovaApis.md "Apache Cordova is a set of device APIs that allow a mobile app developer to access native device function such as the camera or screen orientation from JavaScript. Uniface supports a selected set of these plugins,").

  4. Create a mobile startup shell to define the mobile app properties. For more information, see [Define a Startup Shell](definingStartupShells.md "A startup shell is required to run Windows and character-based applications, or generate a mobile app for mobile devices, such as phones and tablets. You can also define a shell for customized application server.").

  5. Create a resource bundle of icons and splash screens that are required on your target platform. For more information, see Prepare a Resource Bundle.

  6. Build the mobile app by submitting the startup shell to the Buildozer service, which generates the installable app packages for the target platforms. For more information, see [Build a Mobile App](buildingMobileApps.md "Uniface integrates with Buildozer to build your mobile app into deployable app packages.").

  7. Download the generated apps for testing and publishing.

**Subtopics**

  * [Constructing Dynamic Server Pages](ConstructingDynamicServerPages.md)  
Dynamic serer pages are used in web applications and mobile apps to provide a responsive user interface.
  * [Define a Mobile App Shell](definingMobileShells.md)  
You need to create a mobile app shell to build your app using the Buildozer build service.
  * Prepare a Resource Bundle  
To help you prepare a resource bundle with the required directory structure and image files for your mobile app, you can use the Resource Folder Maintenance tool.
  * [Create a Java Keystore](creatingAndroidKeystores.md)  
A Java KeyStore (JKS) is a repository of security certificates. It is required when building mobile apps for Android and for web security encryption.
  * [Create Certificates and Provisioning Profiles for iOS](creatingAppleCertifcates.md)  
When you build mobile apps for iOS devices, you need to supply a signing certificate, provisioning profiles, and an app ID.
  * [Build a Mobile App](buildingMobileApps.md)  
Uniface integrates with Buildozer to build your mobile app into deployable app packages. 
  * Configure Buildozer Projects  
The first time you build your mobile app, the Buildozer web site is opened to a page that lists the projects required to build the new app.