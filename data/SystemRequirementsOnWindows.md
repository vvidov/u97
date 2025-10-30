[📋 Table of Contents](../toc.md)

---

# System Requirements for Microsoft Windows

Uniface supports many different platforms and databases, but not all products and functionality are available on each platform. 

For the supported platforms and databases, consult the readme.htm file or the Platform Availability Matrix. 

## Hardware

For the hardware requirements of the Uniface Development Environment, see the readme.htm file in the Uniface installation directory. 

## Installation Directories and Administrator Rights

To install Uniface in the default location under C:\Program Files\, you need administrator rights. 

By default, Uniface creates the following directories:

  * C:\Program Files(x86)\Uniface\Uniface VersionUniface application files 

  * C:\Users\UserAccount\Documents\Uniface Version Developmentdefault location for user data, including the Repository, log files, export files, and other application data files that can be edited by the user.

During installation you can specify different directories for the program files and user data.

## Database

SQLite is automatically installed when you install Uniface.

If you want to use another DBMS for the Repository, you must configure Uniface after installation to use another supported database. 

## Licenses

During installation, the Dynamic License Manager (DLM) is automatically installed if it is not already available. If you prefer, you can install it separately prior to installing Uniface. 

![Note icon](../images/note_icon.gif)Note: Licenses are not required to install Uniface, but they do need to be available to run Uniface applications after they have been installed. It is therefore possible for Uniface to be installed successfully, but to encounter license problems at runtime. 

## Web Servers and Servlet Engines

The default installation includes a fully-configured Apache Tomcat HTTP Server and servlet engine. If you already have your own web server, you can configure it to run Uniface applications after installation.

Uniface web-based applications can be used with any web server capable of connecting to a servlet engine that is compliant with the 2.3 or 3.0 Java servlet specification. These include:

  * Apache Tomcat HTTP Server and servlet engine

  * Internet Information Server (IIS)

  * IBM WebSphere 

  * IBM HTTP Server 

## LDAP Servers

LDAP servers, including Active Directory servers, can be used as sources for registration information. Uniface support for LDAP servers includes user authentication, user registration, and user and group synchronization.

For LDAP server support, the following assumptions and requirements are made about the LDAP organizational structure: 

  * Groups, users, and organizational units can only be placed in organizational units. 

  * Data is synchronized only for assigned user membership to groups and Uniface-defined user data; any other membership or data is not synchronized.