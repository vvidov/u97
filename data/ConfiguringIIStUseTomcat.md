[📋 Table of Contents](../toc.md)

---

# Configuring Microsoft IIS to Use Tomcat

By default, a Uniface installation uses its own Apache Tomcat web server and servlet engine. However, for deployment, it is possible to use the Microsoft Internet Information Services (IIS) web server and Tomcat as the servlet engine. 

## Before You Begin

To configure IIS to use Apache Tomcat servlet engine, you need:

  * IIS-Tomcat Redirector, a filter plug-in for IIS that enables it to redirect client requests to Tomcat. It consists of the DLL isapi_redirect.dll and its associated properties file, isapi_redirect.properties. These files are located in the UnifaceInstallDir\common\tomcat\bin\w32 directory. For documentation on using it, consult the Tomcat web site ([tomcat.apache.org/connectors-doc](tomcat.apache.org/connectors-doc)).

  * Uniface 

  * Apache Tomcat Web server (tomcat.apache.org). You can use the Apache Tomcat delivered with Uniface or a separate Tomcat installation

  * Microsoft IIS Web server

  * Sun-Win32 JDK 

![Caution icon](../images/caution_icon.jpg)Caution:

The Tomcat webapp context and IIS virtual directory cannot share the same name.

When installing the Deployment Suite, you are given the option to Configure IIS for use with Uniface. If selected, Uniface tries to configure IIS to use the Tomcat servlet engine delivered with the Uniface APS. Configuration fails if IIS is not installed, or if it has been previously configured to run the servlets provided with the Uniface APS products. 

Perform this procedure if one of the following circumstances apply:

  * You plan to use the Microsoft Internet Information Services (IIS) Web server and Tomcat as the servlet engine, where the Tomcat installation is _not_ the one delivered with the APS. 

  * You chose the option Configure IIS for use with Uniface when installing the Deployment Suite, but received the following error: 

IIS could not be configured for use with Uniface, either because IIS is not installed, or because the jakarta filter, the jakarta or the unifaceview virtual directory already exists within IIS. 

  1. If you are using a Tomcat installation other than that delivered by Uniface, copy the desired .xml files from UnifaceInstallDir\common\tomcat\conf\Catalina\localhost to a similar location in your Tomcat directory. For Uniface, this is uniface.xml.

  2. Open the file isapi_redirect.properties in a text editor and ascertain the locations of the following files: 

     * workers.propertiesthis is the value for the property worker file. The workers.properties file describes the hosts and ports used by the Tomcat worker process. A worker is a Tomcat process that accepts work from the IIS web server. 

     * uriworkermap.propertiesthis is the value for property worker_mount_file. The uriworkermap.properties file maps URL path patterns to Tomcat worker processes. 

![Note icon](../images/note_icon.gif)Note: The following instructions for refer to a Tomcat worker process called uniface. You can replace uniface with the Tomcat worker process that you plan to use for any Uniface product.

  3. Edit the specified workers.properties file in a text editor. 

     1. For each application, define a worker. For more information, consult the 

     2. Locate the worker.list line and add the parameter myworker, separated by a comma from other parameters. 

For example:
            
            worker.list=worker.uniface,ajp13

     3. Save and close the file.

  4. Edit the uriworkermap.properties file to add URL path information for the ISAPI Tomcat redirector. 

     1. Open the specified uriworkermap.properties file in a text editor and add the required worker mappings at the bottom of the file. For more information, consult the .

For example:
            
            # --- Worker mappings for Uniface ---
            /uniface/*=$(uniface.worker)
            
            #--- End Uniface worker mappings ---

     2. Save and close the file.

  5. Apply the changes by stopping and restarting the World Wide Web Publishing Windows service and Tomcat.