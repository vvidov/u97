[📋 Table of Contents](../toc.md)

---

# Z

Set row-level locking. 

USYS$INS_PARAMS Z

## Use

OpenIngres 2.0 and higher. 

## Description

If you specify this connector option, all tables in the session are set for row-level locking. 

When using row-level locking, the following restrictions apply: 

  * Tables to be row-level locked must be created with a page size other than the default 2 KB. To do this, add the following clause when creating tables for row-level locking either within the Create Table Utility or on the fly: 
        
        with page_size = 4096

  * The Ingres database must be configured to enable caches for 4 KB tables, as well as to run as a Fast Commit server. See your Ingres documentation for information on how to do this. 

This connector option is ignored if used with the INS U4.0 connector and a TM-enabled path.