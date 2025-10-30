[📋 Table of Contents](../toc.md)

---

# Create Certificates and Provisioning Profiles for iOS

When you build mobile apps for iOS devices, you need to supply a signing certificate, provisioning profiles, and an app ID.

## Before You Begin

For more information, see [Apple Certificates and Provisioning Profiles](appCertificatesAndProfiles.md "iOS apps need to be signed with a valid signing identity and must also include a provisioning profile. You can create the signing identities, certificates, and provisioning profiles on the Apple Developer website. \(developer.apple.com\)").

  * You must have an Apple Developer Account to create these files. To enroll in the Apple Developer Program, go to What You Need to Enroll at the Apple Developer site (developer.apple.com).

  * Your Apple developer ID must have the role of Agent or Admin to create Apple app IDs and provisioning profiles, and it must not be registered for two-step verification.

![Note icon](../images/note_icon.gif)Note: Buildozer does not support two-step verification for iOS, which requires you to verify your Apple ID using one of your devices or another approved method.

To register the App ID and create the provisioning profile, you will need to sign in to the Apple Developer site.

  1. Create a signing certificate for your iOS app. 

You can have Buildozer generate a .p12 distribution certificate using your Apple ID: 

     1. Login to the Buildozer website, go to the Keys & Credentials tab.

     2. Ensure that you have added your Apple Developer ID under Apple Member Center & iTunes Connect Logins.

     3. Click Apple Signing/Distribution certificates and press Generate a certificate.

     4. In the resulting dialog, provide a certificate name, select your Apple account, and a pass phrase for encryption. 

Buildozer generates the certificate and adds it to the list of available certificates so that you can use it in configuring the build project.

This certificate is also registered with Apple and will appear in the list of certificates when you log in to developer.apple.com. 

Alternatively, you can manually create a certificate and upload it to Buildozer. You can use a third party tool such as OpenSSL to generate a .p12 certificate, or you can use the Apple Developer site and the Keychain app on a Mac. For more information, consult the relevant documentation, such asBuilding an iOS signing key for PhoneGap in Windows or Maintaining Your Signing Identities and Certificates. 

  2. Create an App ID, as described in Maintaining Identifiers, Devices, and Profiles. 

  3. Create a provisioning profile that uses the certificate: 

     1. Log in to developer.apple.com.

     2. In the Provisioning Profile section, click the + button to add a new one.

     3. Select the type of profile, such asApp Store or Ad Hoc, and click Continue.

     4. Select your App ID from the drop down list and click Continue.

     5. Select the certificate you created in step 1. 

![Note icon](../images/note_icon.gif)Note: Apple does not provide a name for .p12 certificates, so you must rely on the type and expiration date to identify it. 

     6. Select your App ID from the drop down list and click Continue.

     7. If you chose, Ad Hoc as the type, select the devices you want to use for testing and click Continue.

     8. Enter a name for the profile, such as <AppName> Ad Hoc. 

For more information, see Creating Provisioning Profiles Using Your Developer Account on developer.apple.com.

  4. Download the provisioning profile file and upload this file to Buildozer when configuring the project.

For more information, see Configure Buildozer Projects.

**Related Information**  

[Apple Certificates and Provisioning Profiles](appCertificatesAndProfiles.md "iOS apps need to be signed with a valid signing identity and must also include a provisioning profile. You can create the signing identities, certificates, and provisioning profiles on the Apple Developer website. \(developer.apple.com\)")