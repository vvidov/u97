[📋 Table of Contents](../toc.md)

---

# Create a New WebSphere Application Server

## Before You Begin

Before you begin these steps, make sure that the host identifier localhost works, by typing ping localhost on the iSeries command line. If localhost does not work, WebSphere will not be able to create new application servers. If you are convinced that localhost works, continue with the following steps. 

  1. Start a Web browser and browse to the HTTP Administration Web page of your iSeries:

(If your default port number is not 2001, use the actual port in this URL.)

If you get an error saying that the requested URL could not be retrieved, check that the HTTP Administration Server is running. To do so, use the iSeries Navigator under Network ► Servers ► TCP/IP. The right pane of the Navigator lists an entry named HTTP Administration. If its status is not Started, right-click it and choose Start. Alternatively, start it using the CL command:
         
         STRTCPSVR SERVER(*HTTP)
                   HTTPSVR(*ADMIN)

After about 30 seconds, you should be able to retry the above link. 

  2. When prompted for a user name and password, enter a valid OS/400 user profile name and password, one with adequate privileges to administer an HTTP server. 

  3. On the iSeries Tasks page, click the IBM Web Administration for iSeries link.

  4. On the IBM Web Administration for iSeries page, choose the tab labeled Manage

  5. In the left pane, under Common Tasks and Wizards, click Create Application Server. 

On the right side, an informational page about creating WebSphere Application Servers appears. Click Next at the bottom of the page.

  6. Supply a name and description for your application server, for example, UNIFACE. Then click Next.

  7. Optionally, associate an HTTP server with the Uniface Server. You can also select Do not associate an external HTTP server with this application server. 

In the following steps, it is assumed that you have no HTTP server. Click Next when you are finished.

  8. Enter a port number to which the application server will listen. 

The application server will reserve 15 consecutive port numbers, so be sure that this range of 15 port numbers does not conflict with the port numbers of Uniface Routers that you might be running. If you chose not to have an associated HTTP server, the port number you enter here must be specified in the URL when you access the WRD later on. Click Next when you're finished.

  9. When prompted for the sample applications to install, you can choose the DefaultApplications sample, which contains Hello. 

For the WRD, you do not need any, but for testing whether the application server works, you can use Hello. This lets you test the application server before you install the wrd.war file. Click Next when you're finished.

  10. On the Identity Tokens, click Next.

Accept the default and do not configure these, unless you need them; the WRD does not need them.

The last page is a summary of all the input that you have provided so far. It also displays URLs with which the sample applications can be accessed. You can use these to test your application server after you have started it, below. 

  11. Click Finish to start the creation process.

The creation process can take rather a long time, depending on the type of machine you have and its workload. You can monitor its progress using WRKACTJOB; in the QHTTPSVR subsystem, some JVM jobs will be busy creating the application server. 

On the Web administration page, which is regularly refreshing itself, you will see a yellow bullet and the word Creating, at the top of the left pane. The page Manage All Servers is automatically displayed when the creation process has finished, after which your new application server will appear in the list, with status Stopped.

  12. Select the new application server and click Start.

The color of the bullet changes to yellow, and the status changes to Starting. 

Starting an application server might take some time. Also, because this page does not refresh automatically, you must click Refresh periodically. 

When Starting changes to Running, the application server is running.

  13. If you installed the DefaultApplications sample, test the new application server. 

Open a new browser and type the URL for the hello application that was shown on the summary page. Assuming you did not change the default port number, it looks like this:

This URL should produce a page with the text Hello from the WebSphere Application Server! displayed, among other things.