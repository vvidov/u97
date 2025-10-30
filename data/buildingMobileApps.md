[📋 Table of Contents](../toc.md)

---

# Build a Mobile App

Uniface integrates with Buildozer to build your mobile app into deployable app packages. 

## Before You Begin

You must have a Buildozer developer account associated with your organization's main Buildozer account. 

Create a mobile startup shell and define the app properties. For more information, see Define a Mobile App Shell.

  1. In the startup shell editor (Define Startup Shell Properties), click Build App to open the Buildozer dialog.

  2. If you do not yet have a Buildozer account, click the link to Create a Buildozer account.

This takes you to the Buildozer account page for Uniface, where you can enter the required credentials and sign op for the desired billing plan. For more information, see Create Buildozer Accounts.

  3. Enter the credentials for your Buildozer developer account and click Logon.

By default, you will stay logged in under this account until you press Logoff, or until you quit the Uniface Development Environment. Alternatively, you can choose the following options:

     * Remember methe entered email address will be loaded into the field the next time you choose Build App.

     * Keep me logged inyou will be kept logged in to Buildozer, even when you quit the Uniface Development Environment.

Every developer account is associated with at least one master account. After the credentials are verified, a list of valid master accounts is displayed. 

Figure 1. Buildozer Submission Form  
![Buildozer Submission Form](../images/BuildozerForm.png)

  4. Click Build. 

![Note icon](../images/note_icon.gif)Note: If multiple accounts are displayed, first select the master account under which you want to submit the build.

This submits the app resources and property definitions to Buildozer, which is confirmed by a status message Upload successful.

  5. If this is the first time you have built the app, you must go to the Buildozer web site and setup the app projects.

![Go to Buildozer website message.](../images/SetupProjectsMsg.png)

For more information, see Configure Buildozer Projects.

  6. To monitor the status of your build, click the Status button, which takes you to the Buildozer web site.

When a build is complete, Buildozer sends an email with a link that enables you to install the app on a device. 

  7. Download the completed apps from the Buildozer site for testing and deployment. 

  8. To logoff, click Logoff, and then press Cancel to return to the startup shell editor.