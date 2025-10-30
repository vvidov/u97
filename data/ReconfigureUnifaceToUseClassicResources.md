[📋 Table of Contents](../toc.md)

---

# Reconfigure Uniface for Classic Deployment

The Uniface Development Environment is installed to run in standardized deployment modeit reads its resources from Uniface archive files (UAR) and compiles output into standardized output directories. If necessary, it can be configured for classic deployment instead.

  1. To configure Uniface to compile objects to the classic Repository and file locations: 

     1. In the usys.asn file, set $SEARCH_RESOURCES to  resources_last.

     2. In the idf.asn file, remove the $RESOURCES_OUTPUT setting.

  2. To configure the Development Environment itself to run in classic deployment mode:

     1. In usys.asn. remove the $SEARCH_RESOURCES setting from usys.asn.

     2. In \uniface\adm\idf.asn, add the following contents to the [FILES] section:
            
            [FILES]
            usys:idf.aps            usysuniface:components\idf.aps
            
            usys:usys*.frm          usys:usys*.frm
            usys:usys*.svc          usys:usys*.svc
            
            common:uu*.frm          usys:..\components\uu*.frm
            common:uu*.svc          usys:..\components\uu*.svc
            common:ur*.svc          usys:..\components\ur*.svc
            
            ulibrary.chm      usysuniface:doc\ulibrary.chm

**Related Information**  

Standardized Deployment

[Classic Deployment](classicDeployment.md "The classic deployment approach stores runtime objects in a variety of formats and locations. It is less compact and more complicated to use than the standardized approach.")