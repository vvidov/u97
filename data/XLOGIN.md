[📋 Table of Contents](../toc.md)

---

# [XLOGIN]

The [XLOGIN] section specifies the network paths that require extended login.

PATHS {=} NetworkPath1, ... , NetworkPathN

## Arguments

NetworkPathname of a path, without the dollar sign ($), that leads to a network connector.

## Description

During the connection process, the user name and password from the connect message are authenticated using the normal operating system authentication scheme. The user name and password must be a valid combination recognized by the server machine. The standard Uniface function that performs this authentication returns TRUE or FALSE. 

This does not convey a great deal of information, so extended login functionality is available on some platforms (currently, Sun Solaris and MVS). This enables the user to pre-validate the user name and password and retrieve any informational messages, such as password expiration or that the account is temporarily blocked, and so on. It also allows the user to change the password for that account. 

The default extended login functionality can be overwritten or further extended by a client/server security driver, if it is available.

You can enable this functionality by specifying the paths to which it should apply to in the [XLOGIN] section of the assignment file. 

The following example shows that the paths tcp1 and tcp3 require extended login: 

    [PATHS]
    $tcp1 = tcp:servermachine1+13001|user|?|ust
    $tcp2 = tcp:servermachine2+13001|user|password|ust
    $tcp3 = tcp:servermachine3+13001|?|?|ust
    $def = $tcp1
    $uuu = $tcp1
    $idf = $tcp2
    $sys = $tcp3
    
    [XLOGIN]
    PATHS = tcp1, tcp3

**Related Information**  

[Assignment Settings](Assignments.md "An assignment setting is a setting or definition in an assignment file that determines one aspect of the behavior or environment of a Uniface application. Assignment settings can specify the location of application resources and servers, set environment variables, define application logicals, and set Uniface system settings to influence runtime behavior.")

[[PATHS]](_PATHS__B0236B10C625722C3F49EB784E470F60.html "Settings in the \[PATHS\] section direct paths to DBMS, network, or GUI connectors. Path assignments can include path-to-connector assignments and path-to-path assignments.")