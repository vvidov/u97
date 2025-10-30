[📋 Table of Contents](../toc.md)

---

# USYSNET

USYSNET is an internal component that handles authorization requests for network paths included in the [XLOGIN] section of an assignment file. 

## Using and Modifying USYSNET

USYSNET is used by Uniface to log on to certain network paths. If necessary, you can activate the component operations in Proc UAUTHINFO and UCHANGEPWD, or you can override default Uniface behavior by writing your own USYSNET component. 

To write your own variant of USYSNET, create a service named USYSNET using a signature that has the UAUTHINFO and UCHANGEPWD operations. 

![Caution icon](../images/caution_icon.jpg)Caution:

A customized USYSNET component overrides the USYSNET packaged with Uniface. 

## Operations

For descriptions of the available operations, see the sub-topics.

**Subtopics**

  * [UAUTHINFO](UAUTHINFO.md)  
Handles extended logon requests. 
  * [UCHANGEPWD](UCHANGEPWD.md)  
Changes a network password. 

**Related Information**  

[[XLOGIN]](_XLOGIN__84A7E753A4AAC9FB0FE82B5C77ED4C1F.html "The \[XLOGIN\] section specifies the network paths that require extended login.")

Change Password

[Log On](USYSIDX.md "Log on to a network or database path.")

[Logon Information](USYSIDI.md "The Logon Information form displays network server messages during logon. These messages are dependent on the operating system of the network server.")