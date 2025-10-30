[📋 Table of Contents](../toc.md)

---

# nls

Enable multibyte character sets. 

USYS$SOL_PARAMS = nls : on | off

## Description

This connector option enables multibyte character sets. For more information, consult your solidDB documentation . 

When the nls option is on, DBMS wildcard literals are not supported. This option has no effect on Uniface wildcards. 

The difference between a DBMS wildcard literal and a Uniface wildcard is that a Uniface wildcard is translated into the DBMS wildcard. Wildcard literal support means that if a DBMS wildcard is included in the actual data, it is escaped out so that the DBMS does not treat it as a wildcard. 

In other words, if the actual data includes a percent sign (%), and wildcard literals are supported, the % in the data is escaped out and treated like a percent sign and not a wildcard by the DBMS. 

**Related Information**  

solidDB Data Packing