[📋 Table of Contents](../toc.md)

---

# insunis

When you install Uniface on Unix, the installation program generates a shell script called insunis (or insunis.com on OpenVMS) that defines Unifaces environment variables. 

Type| Value  
---|---  
Default location: | UnifaceInstallDir/common/adm  
  
## Description

Table 1. Environment Variables Defined in insunis |    
---|---  
urouter |  urouter.sh (Unix) or urouter.com (VMS) Uniface Router executable  
idf |  IDF executable for deployment purposes   
uniface |  Uniface executable   
udeploy |  Deployment utility executable   
urm |  Resource manager executable   
USYS |  Directory containing Uniface system components   
USYSADM |  Directory containing Uniface assignment files; can be overridden with the [/adm](adm.md "Specify the directory where the application's configuration files are located") flag   
USYSBIN |  Directory containing Uniface executables   
USYSLIB |  Directory containing dynamically loadable libraries, or shared objects  
USYSINS |  Uniface installation directory   
USYSCOM |  common directory   
USYSUNIFACE |  uniface directory   
  
## Unix

To set the environment variables, insunis must be executed from either the /etc/profile file or the individual users .profile file. 

To set these variables globally, ensure that the /etc/profile file contains the following: 

     . {UnifaceInstallationDirectory}/common/insunis[Id]

## OpenVMS

To set the evnrionment variables, insunis.com must be executed from the individual user's login.com, or from userver.template, which is in the bin directory. 

To set these variables globally, ensure that the login.com or userver.template contains the following:

     @[{UnifaceInstallationDirectory}.common.adm]insunis