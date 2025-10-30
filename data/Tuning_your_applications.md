[📋 Table of Contents](../toc.md)

---

# Improving Performance of Web Applications

Although Uniface applications are infrastructure independent at deployment, significant performance enhancements can be achieved by paying attention to the design of your applications, and the operation of your Web server.

## Improve the Performance of the Uniface Application

  * In the Uniface server's assignment file (for example, wasv.asn), disable the $TEST_MODE_COMPONENTS assignment setting. For more information, see [$TEST_MODE_COMPONENTS](TESTMODE_COMPONENTS.md "Allow the most recently compiled component to be instantiated in a running application.").

  * Retrieve global objects and descriptors from files (UAR, DOL, URR) rather than from a DBMS table. This is usually faster. 

For example, for classic deployment, create the dol and the urr files using the /dol and /urr command line switches. In the server's assignment file, set $SEARCH_OBJECT and $SEARCH_DESCRIPTOR to FILE_FIRST or FILE_ONLY (default). For more information, see [$SEARCH_OBJECT](SEARCH_OBJECT.md "Specify the order of searching for compiled objects in classic deployment.") and [$SEARCH_DESCRIPTOR](SEARCH_DESCRIPTOR.md "Specify the search order for descriptors for classic deployment.").

  * Disable the generation of log files.

## Tune the Servlet

Decide how many application server instances of the Uniface Server can be started to deal with user requests. If the number of requests exceeds the number of servers, a queue of requests may form, depending on your Web server and WRD architecture.

In the servlet specification, assign appropriate values to the parameters ASVTIMEOUT, MAXFILEUPLOADSIZE, MAXFILEUPLOADS, and RESOURCETIMEOUT to balance the loads and the performance.

##  Tune the Web Server

  * If possible, try to reduce the amount of additional processing performed on the Web server system. For example, if your Uniface server currently runs on the same system as your Web server, consider moving it to another system.

  * Consult your Web server documentation for information on techniques and considerations for improving its performance.

**Related Information**  

Configuration Settings: Uniface Servlet