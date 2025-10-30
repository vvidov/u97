[📋 Table of Contents](../toc.md)

---

# How a Uniface Web Application Works

A Uniface web application consists of one or more components that run in a Uniface Web Application Server and are accessed from a client browser via the HTTP protocol. 

The user interface of the application is provided by dynamic and static server pages (DSPs and USPs), which generate HTML pages in response to client requests. 

To explain how a Uniface web application works, the default web deployment environment provided by Uniface is assumed. Other web servers will have a different configuration, but the basic procedure is the same.

Assume that the URL of the web application is: 

where: 

  * server-machineIP address or domain name of the machine where Tomcat is running 

  * 8080port number that the servlet engine listens on

  * unifacevirtual directory containing the web application's configuration file, web.xml. This contains the definition of the Uniface Java servlets and their startup parameters. 

  * wrdname of the Uniface Java servlet for the Uniface Web Request Dispatcher. 

  * my_server_pagename of a Uniface server page 

The figure shows the information flow between the WASV, Tomcat, and the web browser in handling this request.

![Graphical content.](../images/webbrowser.jpg)

  1. The web browser sends the HTTP request () to the server (server-machine) via the network.

  2. The web server (Tomcat) receives the HTTP request (because it is listening on port number 8080), and starts the WRD servlet.

     1. Based on the information in the URL (/uniface/wrd/my_server_page), Tomcat locates and reads the configuration file web.xml to get the WRD servlet definition: 
            
            <servlet-mapping>
                <servlet-name>wrd</servlet-name>
                <url-pattern>/wrd/*</url-pattern>
            </servlet-mapping>

     2. Using this definition, Tomcat creates the servlet (an object of the Java class WRDServlet), and calls its run method with the rest of the HTTP request and parameters specified in the <init-param> tags:
            
            <servlet>
                <servlet-name>
                  wrd    
                </servlet-name>    
                <servlet-class>      
                  com.compuware.uniface.urd.WRDServlet    
                </servlet-class>    
                 ... ...  
                <init-param>      
                <param-name>MIDDLEWARE</param-name>      
                 <param-value>UV8:urouter-server-machine+13001|username |password|wasv
                 </param-value>    
                </init-param>  
            </servlet>

  3. The WRD servlet forwards the request (/my_server_page) to the Uniface Router, using information held by the MIDDLEWARE parameter in the web.xml file. This parameter holds the Uniface Router's server name (urouter-server-machine) and the port (13001) on which the Uniface Router is listening, as well as Uniface Router user name and corresponding password. 

  4. The Uniface Router checks the credentials and forwards the request to the Uniface Server, adding information provided in the wasv specification of urouter.asn file.

  5. The Uniface Server calls the component requested in the HTTP request (my_server_page).

After processing the input and generating an HTTP response, the my_server_page component terminates, and all state information, such as the value in component variables, locks, hit lists, and open transactions are closed with it. 

  6. The Uniface Server sends the HTTP response to the WRD servlet, which passes it to Tomcat.

Tomcat sends the HTTP response to the browser, which displays the HTML page to the user.

For more information, see Java Servlets and Web Request Dispatcher (WRD).

**Related Information**  

Uniface Applications

Java Servlets