[📋 Table of Contents](../toc.md)

---

# Temporary Files and Tables for State Management

You can use temporary files or tables for state management. In this case, you need to consider how to identify the records that belong to a specific user and how to clean up orphan records if the user does not return to the site.

For simple state information, you can use the filedump and fileload Proc statement to store and retrieve state information.

If you use temporary files or tables, you need to address the following issues:

  * Session identificationyou need to identify the records that belong to each user by combining with some other method. The method you choose must be foolproof. For example, if you use an IP address, be aware that users sharing a common proxy server to access the Internet appear to have the same IP address. Furthermore, some users can change an IP address between sessions if it is a leased address. For more information, see [Session Management](SessionManagement.md "In a Uniface web application, an HTTP session is a lasting connection between a web user \(the browser\) and the Uniface Web Application Server \(WASV\). Uniface automatically generates a unique ID for each session, which it uses to bind state information held on the server with the current session.") and Session Management for Web Applications.

  * Automatic cleanupstate records should contain a time stamp to allow periodic purging of unwanted data, such as records for users that do not return to the site to complete a transaction. Transactions have greater DBMS I/O overhead due to the need to read and write records for each request. 

For managing complex or high-volume state information, database tables provide a better mechanism than temporary files to store information temporarily. To identify which records belong to a user you can use one or more of the following methods:

  * Generate a primary key for the table and write it to a cookie

  * Include the user name as an identifier for records in an authenticated environment

  * Use the session ID, accessible using SESSION in $webinfo("webservercontext")

![Note icon](../images/note_icon.gif)Note: Uniface provides a built-in State Manager Component (USYSSTAT) that maintains state information in a table called USTATE. Default code in the Get State and Set State triggers activates operations on the USYSSTAT component, and demonstrates how you can implement session identification using $instancesname and a session ID. 

**Subtopics**

  * Uniface Table-Based State Management  
Uniface provides a built-in State Manager Component (USYSSTAT) that maintains state information in a table called USTATE. Code in the Get State and Set State triggers activates USYSSTAT operations to store data from component variables to the database table, and retrieve data from the table and load it into component variables.