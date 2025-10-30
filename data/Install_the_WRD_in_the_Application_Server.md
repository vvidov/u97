[📋 Table of Contents](../toc.md)

---

# Install the WRD in the WebSphere Application Server

You must deploy the WAR file (wrd.war), containing the WRD servlet, that you created earlier.

  1. Transfer the wrd.war file to the iSeries IFS.

If the wrd.war file is not located in the iSeries IFS, transfer it to an IFS directory now, using binary FTP, or drag and drop in the Windows Explorer, to a shared IFS directory.

  2. On the Web Administration page, select the Manage tab. 

There are four additional tabs under the top tabs.

  3. In the Application Servers tab, select the newly-created application server in Server.

In this case, UNIFACE/UNIFACE V6.0.

  4. On the left pane, under WAS Wizards, click Install New Application. 

On the right side, the Install New Application page appears. There are two choices: Application is contained in an EAR file, or Application is contained in a WAR file. 

  5. Select Application is contained in a WAR file. 

Wait a few moments for the page to display an edit box labeled IFS path of WAR file, possibly in red. 

  6. Enter or browse for the fully qualified, absolute path to the wrd.war file in the IFS.

A second edit box, labeled Context root, contains the part of the URL that immediately follows the machine name and port number. For example, if you want the Uniface WRD to be accessed when the URL has the following form:

then /uniface would be the context root. 

The next page displays the application name, which should be Uniface Web Request Dispatcher. 

  7. Accept the defaults by clicking Next.

The next page concerns virtual host identifiers. 

  8. If you created some hosts before, choose the right one from the drop-down list. If not, just accept the default default_host by clicking Next.

  9. Click Finish to start the installation of the WRD WAR file. 

A new page is displayed, with a list of all applications currently installed in the application server. The Uniface Web Request Dispatcher is among them, but in front of it is a yellow bullet with an hourglass symbol, indicating that its installation is in progress.

Again, depending on your machine type and its workload, this might take some time to complete. When it has completed, the yellow bullet changes to red, which indicates that it is installed but not running.