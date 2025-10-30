[📋 Table of Contents](../toc.md)

---

# Application Models for the Repository

Your application models describe the entities of your own databases. These definitions are held in the Uniface Development Repository. The application models for the entities of the Repository define how your definitions are stored. 

The table lists the application models that contain the definitions for entities of the Repository. 

Table 1. Repository Application Model Application model  |  Contents  |  Default path   
---|---|---  
DICT |  Entities required by the Uniface Development Environment.  |  $IDF   
PRINTER |  Entity for print job models.  |  $SYS   
SYSENV |  Entities required to define permissions and preferences.  ![Note icon](../images/note_icon.gif)Note:  The default path of the application model SYSENV is $SYS. However, assignments in the default USYS:usys.asn direct these entities to $UUU.  |  $SYS  
TEXT |  Entities required by both the Development Environment and the Uniface runtime system.  |  $UUU   
  
Understanding these application models and their entities can be important when you build the assignments that define your Uniface environment. 

**Related Information**  

Assignment Settings