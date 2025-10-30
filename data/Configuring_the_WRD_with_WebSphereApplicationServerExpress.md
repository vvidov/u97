[📋 Table of Contents](../toc.md)

---

# Configuring for Web Deployment on iSeries

To set up a Uniface Web environment, you need to configure the various pieces of the Web Application Server architecture to work with each other.

This is best accomplished by a configuration strategy in which you start with a basic configuration, add in the individual components, and test after each step to ensure that the components are working correctly with each other.

It is assumed that you are familiar with the Uniface architecture and its components, the Web Request Dispatcher (WRD), and Web Services. 

You need the Uniface installation e-distribution containing the webapps and webext directories; these directories are to be copied onto your iSeries. 

![Note icon](../images/note_icon.gif)Note: The following procedures apply to WebSphere Application Server - Express, version 6.0 on V5R3 and up.

  1. Configure the WRD and Create a wrd.war File on iSeries  

  2. Create a New WebSphere Application Server  

  3. Install the WRD in the WebSphere Application Server  

  4. Start and Test the WRD with WebSphere  

**Subtopics**

  * Configure the WRD and Create a wrd.war File on iSeries  
The IBM WebSphere Application Server can deploy applications that are in the form of a .war file (or an .ear file). The Uniface Web Request Dispatcher (WRD) servlet is not in this format, so it must be packaged into a .war file. 
  * Create a New WebSphere Application Server  

  * Install the WRD in the WebSphere Application Server  
You must deploy the WAR file (wrd.war), containing the WRD servlet, that you created earlier.
  * Start and Test the WRD with WebSphere  

**Related Information**  

Web Services