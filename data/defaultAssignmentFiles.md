[📋 Table of Contents](../toc.md)

---

# Default Assignment Files

Default assignment files for Uniface products and servers are automatically created when you install Uniface. 

Assignment files that are common to several Uniface products and servers are located in the \common\adm subdirectory of the installation. Assignment files that are specific to a Uniface product are located in the product's \adm subdirectory.

The following assignment files are used by Uniface: 

Table 1. Default Assignment Files  Assignment File  |  Default Location  |  Description   
---|---|---  
dbms.asn |  \common  |  Configures the database connector, logon path, and options  
usys.asn |  \common  |  Used by all Uniface applications.   
urouter.asn |  \common  |  Used by the Uniface Router  
urmon.asn |  \common  |  Used by the Uniface Router Monitor  
idf.asn |  \uniface  |  Used by the Uniface Development Environment  
userver.asn |  \uniface  |  Used the Uniface Server  
wasv.asn |  \uniface  |  Used by the Uniface Web Application Server  
usyschr.asn |  \uniface  |  Used by all Uniface applications running in character mode.  Not created on iSeries.   
  
On iSeries, assignment files are created in the installation library, as separate members in file ASN. 

**Related Information**  

[dbms.asn](dbms_asn.md "The dbms.asn file is a basic assignment file containing the DBMS assignment settings.")

usys.asn

urouter.asn

urmon.asn

idf.asn

[wasv.asn](asv_asn.md "The wasv.asn file is a basic assignment file for the Web Application Server.")

usyschr.asn