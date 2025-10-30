[📋 Table of Contents](../toc.md)

---

# Requirements for Mobile App Development

Uniface takes away a great deal of the complexity of developing mobile apps for Android and iOS devices. However, there are some issues that you will need to manage and address yourself, especially before publishing your app to an app store. 

## Third Party Accounts

You need a Uniface mobile development license to build apps with Uniface. To do so, contact your Uniface representative. 

In addition, you need to set up accounts with Buildozer, Google, and Apple. These agreements are independent of your Uniface license.

Buildozer

Uniface integrates with the Buildozer web service to build mobile apps, but you must have a master account with Buildozer. The master account can be associated with individual accounts for authorized developers who you invite to use the account. For more information, see [Create Buildozer Accounts](creatingBuildozerAccounts.md "To build Uniface mobile apps, your organization must have a master Buildozer account. This account can be used to invite individual developers to use the account for mobile app development.").

Google

If you intend to deploy your app on Android devices, you need to have a Google Play Developer Account, which enables you to submit your app to the Google Play Store. To obtain an account, go to the page  at developer.android.com.

For more information on publishing Android apps, see the pages  and  at developer.android.com.

Apple

If you intend to deploy your app on iOS devices, you need to enroll in the Apple Developer Program. This enables you to create the certificates, signing identities, and provisioning profiles that are required to sign the app. For more information, see [Apple Certificates and Provisioning Profiles](appCertificatesAndProfiles.md "iOS apps need to be signed with a valid signing identity and must also include a provisioning profile. You can create the signing identities, certificates, and provisioning profiles on the Apple Developer website. \(developer.apple.com\)").

To enroll in the Apple Developer Program, go to What You Need to Enroll at developer.apple.com.

For more information on the Apple workflow for deploying iOS apps, consult Apple's  at developer.apple.com. 

## Buildozer Projects

To build a deployable app, Uniface definitions are submitted to the Buildozer build service, which uses this information to build two projects for each OSa Test project that is used to build an app that can be debugged using browser-based tools, and a Production version which cannot be debugged. 

The first time that you submit an app to Buildozer, you will be prompted to configure each of these projects. This includes generating or uploading certificates. For more information, see Configure Buildozer Projects.

## Keystores, Certificates, and Provisioning Profiles

Mobile apps must be signed with appropriate certificates. You can create your own certificates or have Buildozer build them for you: 

  * For Android apps, you can use Buildozer's own Java keystore. This is useful during development, but it is recommended that you create your own keystore for signing apps to be distributed.

To create your own keystores, you can use third-party tools, such as Java keytool. For more information, see [Create a Java Keystore](creatingAndroidKeystores.md "A Java KeyStore \(JKS\) is a repository of security certificates. It is required when building mobile apps for Android and for web security encryption.").

  * For iOS, you can have Buildozer generate a .p12 certificate using your Apple Developer ID. 

Apple also requires you to provide a provisioning profile that specifies an App ID, the certificate to use, and device profiles. You can create these using the tools available at the developer.apple.com web site. For more information, see [Apple Certificates and Provisioning Profiles](appCertificatesAndProfiles.md "iOS apps need to be signed with a valid signing identity and must also include a provisioning profile. You can create the signing identities, certificates, and provisioning profiles on the Apple Developer website. \(developer.apple.com\)") and [Create Certificates and Provisioning Profiles for iOS](creatingAppleCertifcates.md "When you build mobile apps for iOS devices, you need to supply a signing certificate, provisioning profiles, and an app ID.").

**Subtopics**

  * [Buildozer](buildozer.md)  
Buildozer is a build automation and deployment tool for mobile developers. Uniface integrates with Buildozer so that you can build the required app packages for the mobile apps you create with Uniface.
  * [Apple Certificates and Provisioning Profiles](appCertificatesAndProfiles.md)  
iOS apps need to be signed with a valid signing identity and must also include a provisioning profile. You can create the signing identities, certificates, and provisioning profiles on the Apple Developer website. (developer.apple.com)
  * [Apache Cordova Plugins](apacheCordovaApis.md)  
Apache Cordova is a set of device APIs that allow a mobile app developer to access native device function such as the camera or screen orientation from JavaScript. Uniface supports a selected set of these plugins,