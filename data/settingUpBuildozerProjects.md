[📋 Table of Contents](../toc.md)

---

# Configure Buildozer Projects

The first time you build your mobile app, the Buildozer web site is opened to a page that lists the projects required to build the new app. 

For each target OS, two projects are createda test project and a production project. If you chose both Android and iOS platforms, you will have four projects.

Figure 1. Initial Buildozer New Projects Page  
![Buildozer status page before projects are configured](../images/BuilddozerProjectSetup.png)

  1. For each project, click the project header and choose the build settings. 

     1. For Android, you can choose to use Buildozer's own certificate, at least initially. For your final distribution, it is recommended that you create your own keystore.

![Build settings for Android](../images/BuildozerAndroidSettings.png)

     2. For iOS, you must provide provisioning profiles and certificates that you previously created. For more information, see [Create Certificates and Provisioning Profiles for iOS](creatingAppleCertifcates.md "When you build mobile apps for iOS devices, you need to supply a signing certificate, provisioning profiles, and an app ID.").

![Build settings for iOS platforms](../images/BuildozerIosSettings.png)

  2. To immediately start the build, click Save and queue build.

  3. When you have completed setting up and queuing the projects, you can click All Projects to view the build progress.

![List of build projects](../images/BuildozerProjectsList.png)