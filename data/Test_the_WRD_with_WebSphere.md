[📋 Table of Contents](../toc.md)

---

# Start and Test the WRD with WebSphere

  1. On the Web Administration page, select the Manage tab. 

There are four additional tabs under the top tabs.

  2. Select the Application Servers tab.

  3. In Server:  drop-down list (beneath the tabs), select the application server you have just created, which in our case is named UNIFACE/UNIFACE V6.0.

  4. If the application server is not running, click the green Play button on the left to start the application server. Wait until the word Running appears to the left of the green button.

  5. In the left pane, under Applications, click Manage Installed Applications. 

On the right side, a list of installed applications is displayed. UNIFACE Web Request Dispatcher is among them, and it has status Stopped. 

  6. Select the WRD and click Start.

![Note icon](../images/note_icon.gif)Note: If the Start button is dimmed, then the Enablement field tells you whether it has been started. If the field is enabled, it was started. Enabled applications start when the application server itself starts.

  7. If you set the TESTABLE servlet setting to true in [Configure the WRD and Create a wrd.war File on iSeries](Create_a_WAR_file.md "The IBM WebSphere Application Server can deploy applications that are in the form of a .war file \(or an .ear file\). The Uniface Web Request Dispatcher \(WRD\) servlet is not in this format, so it must be packaged into a .war file."), you can start another browser and enter the following URL:

for example, 

     * PortNumberport number you supplied in [Create a New WebSphere Application Server](Create_a_new_Application_Server.md)

     * ContextRootcontext root you supplied in [Install the WRD in the WebSphere Application Server](Install_the_WRD_in_the_Application_Server.md "You must deploy the WAR file \(wrd.war\), containing the WRD servlet, that you created earlier.").

After a few seconds, you should see the Uniface Test Middleware response page. This indicates that the WRD and the application server are configured correctly.