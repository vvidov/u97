[📋 Table of Contents](../toc.md)

---

# Configure the WRD and Create a wrd.war File on iSeries

The IBM WebSphere Application Server can deploy applications that are in the form of a .war file (or an .ear file). The Uniface Web Request Dispatcher (WRD) servlet is not in this format, so it must be packaged into a .war file. 

You can do this on your iSeries machine under Q-shell, or on a Windows machine on which a Java 2 SDK 1.4 is installed. 

  1. Edit the web.xml file that defines the Uniface servlets.

     1. Use WRKLNK to navigate to the IFS-path-specified/uniface/webapps/uniface/WEB-INF directory and open the file web.xml for editing (you might need to remove the Read-only attribute first).

You can edit on the iSeries using the CL command EDTF or WRKLNK and option 2.

     2. In web.xml, edit two occurrences of a UV8: connection string, specifying the correct host identifier, port number, user name and password, and UST. 
            
            <param-value>UV8:localhost+13001|ChangeThisUser|ChangeThisPassword|wasv</param-value>

        * UV8:introduces the WRD connection string; do not change it.

        * localhost+13001identifies the UROUTER that will receive WRD requests. For a local Uniface installation, you can use localhost as the host identifier.

If you do not know which port number your iSeries UROUTER is listening to, use WRKACTJOB option 5, option 10 to display its job log; the top line shows how the UROUTER was invoked and what its port number is.

        * |ChangeThisUser|ChangeThisPassworduser name and password of an authorized Uniface Server user. The pipe symbols (|) are required separators.

        * |USTa valid UST that the Uniface Router can translate to a Uniface Server invocation, that is, one that has an entry in the Uniface Router assignment file urouter.asn, in the [SERVERS] section. The Uniface default installation has a wasv entry which usually does not need to be changed. The pipe symbol separator is required.

Other configuration settings can also be specified. 

![Tip icon](../images/tip_icon.jpg)Tip: For testing purposes, it can be useful to set the TESTABLE parameter to true. This setting makes it possible to display a test page to confirm that the servlet is running and can connect to Uniface. Once this is confirmed, it is recommended that it be removed or set to false. For more information, see TESTABLE.

  2. Package directories in IFS-path-specified/uniface/webapps/uniface into the .war file using the following command:

jar -cf wrd.war *

  3. Transfer the wrd.war file to the target iSeries.

If you have chosen to do this procedure on a machine other than the target iSeries, you must transfer the wrd.war file to the target iSeries, either by binary FTP, or by drag and drop into a shared IFS directory.

  4. At this point, you can remove the webapps directory, but do not remove wrd.war.

**Related Information**  

Configuration Settings: Uniface Servlet