[📋 Table of Contents](../toc.md)

---

# SMTP Utility Functions

The SMTP utility functions enable you to manipulate lists and parse replies from SMTP servers; they are not required for client/server security drivers. 

The definitions are provided in the C include file usmtpsecsub.h (located in InstallDir\ Uniface\3gl\). 

**Subtopics**

  * [GetItem](sec_GetItem.md)  
Parses a list of items consisting of Name=Value pairs.
  * [PutItem](sec_PutItem.md)  
Builds a list of Name=Value pairs.
  * [ParseReply](sec_ParseReply.md)  
Parses a line from a single-line or multi-line response from an SMTP server into the reply code and the associated message.